# LuxDMX RDM Simulator & Analyzer (RP2350)

A cycle-accurate, **multi-fixture RDM (E1.20) simulator** and, longer term, a standalone
**DMX/RDM analyzer**, built on the **Pimoroni Pico Plus 2 W** (RP2350B). The goal is a bench
tool that's better than anything on the market: put a whole rig's worth of virtual RDM
fixtures on one RS485 bus, behave (and misbehave) like real hardware, and measure exactly how
a controller — specifically LuxDMX's ESP32-S3 — copes.

> Prototyping now, built as a real product. This is its own repository (extracted from the LuxDMX tree).

## Why RP2350
PIO gives exact 250 kBaud break / MAB / turnaround (and can mangle it on demand), which an MCU
UART can't; dual Cortex-M33 + 8 MB PSRAM hold hundreds of fixtures + an on-wire capture; the RM2
radio drives the web UI and the eventual RDM-over-network work.

## Hardware / wiring
- Pimoroni Pico Plus 2 W (RP2350B, 8 MB PSRAM, WiFi/BT, 16 MB flash, USB-C).
- MAX3485 (3.3 V) half-duplex RS485 transceiver:
  - `GP0` → RO (RX)   `GP1` → DI (TX)   `GP2` → DE+RE (low = receive)
  - A/B on the bus with the DUT, common DMX ground, 120 Ω termination.
- Analog bus probe: `BUS_A → A1 (GP41)`, `BUS_B → A0 (GP40)` via 2:1 dividers; firmware computes `A1 - A0` = A−B.
- Optional analyzer taps: `GP5` = UART1 RX (ground-truth framing detector, wire DUT TX/RX-side signal),
  `GP13` = UART0 RX (reply-capture tap from the controller's RDM-reply RX pin). **The rev A carrier PCB
  does not route GP5/GP13** — fly-wire them to the Pico header (pins 7 and 17) + common ground if you
  need those analyzer features. The rev B generator (`hardware/build_test_rig.py`) routes them to a new
  `J_AN` header (`GP5 / GND / GP13`); regenerate + route with KiCad to fabricate rev B.
- The transceiver's RO/DI can be wired either way — auto-detect is on the roadmap (see below).

## Web UI (WiFi)
The sim serves a self-contained dashboard — no internet needed, styling is embedded.
- **First run / no WiFi set:** it brings up its own access point — **SSID** `LuxDMX-RDM-Sim`,
  **password** `luxrdm-sim` — and serves the dashboard at `http://192.168.42.1/`. Open the
  **Settings** tab, enter your network under **WiFi**, and Save; it reboots and joins your LAN
  (its IP is printed on the serial `[boot]` line). Creds are stored in flash (EEPROM); "Forget"
  clears them and drops back to the AP. If it can't join, it falls back to the AP so the page
  stays reachable. (You can also pre-seed a default network by copying
  `src/wifi_secrets.example.h` to `src/wifi_secrets.h`, which is gitignored.)
- Tabs: **Dashboard** (live metrics + RDM activity feed + bus-health bars), **Live Bus** (live 512-channel
  DMX view as bars/grid with per-channel hover, plus a decoded, colour-coded, filterable DMX+RDM packet
  log you can record and download), **Fixtures** (table + bulk generate), **RDM Monitor** (discovery-tree
  log + found devices), **Analyzer** (DMX framing-error counter + refresh/slots/break, Swisson-style, plus
  RDM integrity + E1.11/E1.20 reference), **Stress/Fuzz** (fault injection), **Settings** (turnaround, count, WiFi).
- JSON API: `GET /api/status|/api/metrics|/api/fixtures|/api/log|/api/dmx|/api/capture|/api/wifi|/api/diag`, `POST /api/config|/api/unmute|/api/discover|/api/fuzz|/api/analyzer/reset|/api/wifi|/api/wifi/forget`.
  - `/api/dmx` = the last complete frame (start code, channel count, refresh, framing, hex of the values).
  - `/api/capture?since=<seq>` = decoded packet log since a cursor (DMX markers + every RDM request/response), newest-only so nothing repeats.
  - `/api/wifi` GET = current mode/SSID/IP; POST `{ssid,pass}` saves + reboots; `/api/wifi/forget` clears creds.
  - **POST requests require header `X-Requested-With: dmx-analyzer`** (lightweight CSRF guard; the bundled UI sends it automatically). Example: `curl -H 'X-Requested-With: dmx-analyzer' -X POST http://192.168.42.1/api/analyzer/reset`.
  - **Security note:** the HTTP API has no authentication and the access-point password is fixed/public. Run it on an isolated bench network only; WiFi credentials are stored in plaintext EEPROM.
- WiFi runs on core 0; the RDM engine runs on core 1 with its own PIO state machines (claimed before
  the radio inits), so the web UI never disturbs RDM timing — verified on hardware.

## Console (USB serial, 115200, one command per line)
```
t<us>   responder turnaround delay (E1.20 window 176..2000 us; accepted 100..3000 for fuzzing)
f<n>    active fixture count (1..200), regenerates the virtual bus (spread UIDs)
r       un-mute all fixtures      v  toggle per-DUB depth trace     ?  status
m       metrics (reAsk, resp, rdmReq, badCsum, rxStall, muted)
a       DMX analyzer stats (framing errors / refresh / slots / break);  ar  resets the window
u / ur  ground-truth UART stats; ur also resets the window
l       toggle listen-only (decode/count, never drive the bus)
d       toggle wiring-check LED diagnostic mode (solid=clean, blink=noise)
w       WiFi scan + STA reconnect diagnostic
```
Fuzz injection (drop %, late turnaround, bad checksum, flaky mute, runt break, baud drift) is controlled
through the web Stress tab / `POST /api/fuzz`, not the serial console.
The sim auto-reports each discovery sweep: `[disc#N] discovered X/Y (…missed) responses=… S3-dropped-replies=… turnaround=…`.

## Status
- **M0** bring-up (USB, activity LED) — **done**
- **M1.1** PIO DMX receive (channel-accurate) — **done**
- **M1.2** decode RDM requests (custom PIO RX + message-length framing) — **done**, verified on wire
- **M1.3** reply within the turnaround: DISC_UNIQUE_BRANCH response + DISC_MUTE / unicast DISC_UN_MUTE ACK — **done**
- **M2** many fixtures + real binary-search discovery — **working** (controller walks a deep tree
  and discovers virtual fixtures). Crowded-bus reliability: **root-caused** to ~30% RDM *request*
  corruption at the half-duplex turnarounds (the S3 catches our *responses* fine). See below.
- **M3** GET/SET PID set (DEVICE_INFO, SOFTWARE_VERSION_LABEL, DEVICE_MODEL_DESCRIPTION,
  MANUFACTURER_LABEL, SUPPORTED_PARAMETERS, DMX_START_ADDRESS, IDENTIFY_DEVICE; NACK others) — **done**
- **M4** fault injection (drop % of replies, late turnaround, corrupt checksum, flaky mute, runt break,
  baud drift) — **done**, wired to the web Stress tab / `/api/fuzz`
- **M6** WiFi AP + self-contained web UI + JSON API — **done**, RDM-timing-safe (verified on hardware)
- **DMX framing-error analyzer (issue #64)** — the sim now counts DMX framing errors on the wire like
  a Swisson tester (dedicated pio1 SM samples 8 data + stop bit; break/frame from the inter-slot gap).
  Built to test the "core-separation" fix for [#64](https://github.com/tombueng/LuxDMX/issues/64) —
  **firmware + rig done**, A/B measurement is the next bench step. (Detailed investigation notes were
  kept locally and are not tracked in this repo.)
- **Reliability investigation** (notes kept locally, not tracked in this repo). Headline:
  **no S3 RDM-RX bug** (the S3 catches its responses, reAsk ≈ 0). ~30% of requests arrive corrupt at
  the sim = **~9% rig physical layer** (bias present, controller reset both ruled out) + **~21% the
  sim's own half-duplex turnaround**. To close: logic-analyzer capture (S3 serial = COM5) + a real
  PCB front end for the sim. Do NOT loosen the checksum-validating decoder to hide it.

## Roadmap
- **Close the reliability finding**: logic-analyzer capture of a turnaround; add fail-safe bias and
  re-run the crowded-bus sweep; also re-check the physical RS485 wiring.
- **M5** bus-load model + DMX latency/refresh/flicker meter (how much does RDM traffic hurt DMX?).
- **M4+** more fuzz quirks: preamble-length variation, NACK storms.
- **M7** RDM over Art-Net (ArtRdm) / sACN (E1.31 level + E1.33).
- **Analyzer** standalone DMX/RDM analyzer product (same PIO capture + PSRAM ring buffer core).
- **Web UI next**: per-fixture inline edit, sensor sim, timing-scope (µs break/MAB/turnaround view),
  record/replay of a controller's transaction stream, CSV/PCAP export. (The **Live Bus** tab now covers
  the live DMX channel monitor + a decoded DMX/RDM packet log with text download.)

## Feature vision (why it beats what's on the market)
Bench RDM testers today are either expensive closed boxes or a USB dongle + PC app. This aims to be:
- **A crowded bus in one box** — dozens–hundreds of fixtures with independent UID / address /
  footprint / personality / sensors / mute state, from a single node, no rack of real fixtures.
- **Deliberately hostile** — every out-of-spec timing and malformed-packet trick real fixtures pull,
  toggleable, so a controller gets stress-tested, not just happy-path.
- **Measuring, not just talking** — direct metrics (dropped replies, turnaround histogram, discovery
  tree depth, DMX jitter under RDM load) instead of "seems to work".
- **Standalone + networked** — runs headless on the bench or driven from a web UI; bridges to
  Art-Net/sACN so you can test network→wire RDM.
- **Open** — reproducible, scriptable, and hackable, unlike closed testers.

### Backlog of feature ideas (grow this list continuously)
- Scenario/record-replay: capture a real controller's transaction stream and replay/mutate it.
- Per-fixture fault injection UI (drop N% of responses, add jitter, wrong checksum, NACK storms).
- Sub-devices and proxies (DISC binding UID, managed proxies) for deep discovery tests.
- Sensor simulation with live-changing values + status messages / queued messages.
- Full E1.37-1/-2 PID coverage (dimmer curves, lock states, power, IP settings).
- Discovery collision realism: true overlapping collision waveforms (not just single-responder).
- Timing scope view: break/MAB/turnaround measured to the microsecond, pass/fail vs E1.20 limits.
- DMX side: framerate/flicker analysis, per-slot value graphs, break-length + MBB measurement.
- Export: CSV/JSON transaction logs, PCAP-like capture, shareable test reports.
- Conformance suite: automated E1.20 controller test checklist with pass/fail + evidence.
- Multi-node: several of these boxes on one bus for very large / multi-manufacturer rigs.
- USB or network control API so it slots into CI for the LuxDMX firmware.

## Build & flash
```
pio run -e pico_plus_2w -t upload      # auto-resets into BOOTSEL
```
Serial console 115200 (assert DTR — the RP2350 USB CDC gates output on it).

Web UI: edit `web/index.html`, then run `python3 gen_web.py` to regenerate `src/web_index.h`
(CI checks that the generated header matches the HTML byte-for-byte).


---

<!-- disclaimer-notice:v1 -->
## ⚖️ Haftungsausschluss / Disclaimer

> **Deutsch**
>
> Diese Software bzw. dieses Hardware-Design wird **unentgeltlich** und **„wie besehen" (as is)**
> bereitgestellt — ohne jede ausdrückliche oder stillschweigende Gewährleistung. Insbesondere
> werden **keine Eigenschaften zugesichert** und **keine Garantie** für Mängelfreiheit, Richtigkeit,
> Vollständigkeit, Aktualität, Verfügbarkeit, handelsübliche Qualität, Eignung für einen bestimmten
> Zweck oder die Nichtverletzung von Rechten Dritter übernommen. Die Nutzung erfolgt **auf eigenes
> Risiko**; die Eignung für den konkreten Einsatz ist vor der Verwendung eigenverantwortlich zu prüfen
> — das gilt besonders beim Ansteuern realer Hardware sowie in sicherheits- oder betriebskritischen
> Umgebungen.
>
> Eine Haftung des Autors für Schäden gleich welcher Art, die aus der Nutzung oder Nichtnutzbarkeit
> entstehen, ist — soweit gesetzlich zulässig — ausgeschlossen.
>
> **Unberührt** bleibt die zwingende gesetzliche Haftung: für Vorsatz und grobe Fahrlässigkeit, für
> die schuldhafte Verletzung von Leben, Körper oder Gesundheit, nach dem Produkthaftungsgesetz sowie
> aus einer ausdrücklich übernommenen Garantie. Ergänzend gelten die Haftungserleichterungen der
> §§ 521, 523, 524 BGB für die unentgeltliche Überlassung.
>
> Dies ist Freizeit-/Open-Source-Arbeit; es besteht **kein Anspruch auf Support, Wartung oder
> Weiterentwicklung**, und das Projekt kann jederzeit geändert oder eingestellt werden. Genannte
> Produkt- und Markennamen gehören ihren jeweiligen Inhabern; es besteht **keine Verbindung zu,
> Billigung durch oder Partnerschaft mit** diesen Unternehmen.

> **English**
>
> This software / hardware design is provided **free of charge** and **"as is"**, without warranty of
> any kind, express or implied. In particular, **no warranties and no guaranteed characteristics** are
> given — including, without limitation, merchantability, fitness for a particular purpose, correctness,
> accuracy, completeness, availability, or non-infringement. **Use is at your own risk**; you are
> responsible for verifying suitability for your intended use before relying on it, especially when
> driving real hardware or in safety- or mission-critical environments.
>
> To the maximum extent permitted by applicable law, the author shall **not be liable** for any damages
> whatsoever arising from the use of, or inability to use, this work.
>
> Mandatory statutory liability remains **unaffected** (under German law: liability for intent and gross
> negligence, for culpable injury to life, body or health, under the Product Liability Act, and from any
> expressly given guarantee).
>
> This is a hobby / open-source project with **no obligation of support, maintenance or further
> development**, and it may be changed or discontinued at any time. All product and brand names are the
> property of their respective owners; this project is **not affiliated with, endorsed, or sponsored by**
> them.

The applicable open-source license (see [`LICENSE`](./LICENSE)) governs use, reproduction and
distribution. In case of any conflict between this notice and the `LICENSE`, the `LICENSE` prevails.
