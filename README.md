# PiPicoVNA

An ultra-low-cost, 2-port **Vector Network Analyzer (VNA)** covering **3.5 MHz well into VHF/UHF** (`200 MHz` fundamental, `600 MHz` 3rd harmonic, and experimental 5th-harmonic operation up to `900 MHz`), built around a **Raspberry Pi Pico / Pico 2** and designed to work with **NanoVNA-Saver**.

Developed for undergraduate transmission-line and RF laboratory instruction at Walla Walla University (`rev v0.1`).

> **Status:** Schematic complete (`rev v0.1`), moving into PCB layout and bring-up.

---

## Features & Target Specs

| Parameter | Specification / Target |
| :--- | :--- |
| **Frequency Range** | `3.5 – 200 MHz` (fundamental, $n=1$)<br>`200 – 600 MHz` (3rd harmonic, $n=3$)<br>`600 – 900 MHz` (5th harmonic, $n=5$, experimental) |
| **Measurements** | $S_{11}$ (Return Loss, VSWR, Smith Chart, TDR) and $S_{21}$ (Transmission / Delay) |
| **Ports** | 2× Edge-Launch SMA (`J1`: Port 1 / $S_{11}$, `J2`: Port 2 / $S_{21}$), `50 Ω` |
| **Max DC on SMA Ports** | `< 16 V` (DC-blocking caps `C2, C3` are `16 V` `0402` X7R) |
| **Power** | USB-powered via the Raspberry Pi Pico (`VBUS`, `5 V` — see note below) |
| **Dynamic Range** | `~60–75 dB` below `200 MHz` (limited by `MS5351M`/PCB RF-to-LO crosstalk)<br>`~45–60 dB` (3rd harmonic) • `~20–30 dB` (5th harmonic, antenna/SWR checks) |
| **IF / ADC Sampling** | `10 kHz` IF • `480 kSPS` round-robin (`160 kSPS` per channel, 16 samples/cycle) |
| **ADC+DSP Noise Floor** | `-86 dBFS` (`RP2040` / Pico 1) • `-90 dBFS` (`RP2350` / Pico 2) @ `32 ms` dwell |
| **Host Software** | [NanoVNA-Saver](https://github.com/NanoVNA-Saver/nanovna-saver) over USB CDC (SOLT cal, Smith Chart, TDR) |

---

## Hardware Architecture

- **Synthesizer (`Y3: MS5351M` + `X2: 25 MHz`):** Dual-PLL I2C clock generator (`0x60`) outputting `3.3 Vpp` square waves up to `200 MHz` fundamental.
  - `CLK0` (`PLLA`): RF stimulus
  - `CLK1` (`PLLB`): Shared LO (and `CLK2` optional split LO for `REF` via solder jumper `SJ3`)
  - Local `0402 100 nF` decoupling (`C12, C13`) on `VDD` (Pin 1) and `VDDO` (Pin 7)
- **Attenuator Pads & Splitter (`0402`, `50 Ω`):**
  - Input Pi pad (`R7/R15/R13`): `150 Ω / 33 Ω / 150 Ω` (`5.7 dB`)
  - Delta power splitter (`R14/R16/R17`): `3 × 51 Ω` (`6.1 dB`)
  - `REF` Pi pad (`R6/R21/R8`): `100 Ω / 75 Ω / 100 Ω` (`10.3 dB`)
  - `THRU` Pi pad (`R3/R5/R4`): `120 Ω / 47 Ω / 120 Ω` (`7.35 dB`)
- **Wheatstone Directional Bridge:** `3 × 51 Ω` (`1%`, `0402`) arms (`R9–R11`) plus a hand-wound **`BN43-2402` `2T` bifilar balun (`T_B1`)** to extract reflected waves on Port 1 (`J1`).
- **3× Single-Balanced Schottky Mixers (`REF`, `S11`, `S21`):**
  - Hand-wound `BN43-2402` `2T:2+2T` transformers (`T4, T5, T6`) + `BAS70-04` low-capacitance dual series Schottky diodes (`D5, D7, D6`)
  - Single **`0402 10 nF` RF bypass cap** (`C1, C10, C11`) at each mixer IF node (avoids the `~425–500 MHz` parallel anti-resonance notch caused by adding a parallel `100 pF` cap, while keeping `< 5 Ω` impedance from `3.5 MHz` through `900 MHz`)
  - `51 Ω` (`0402`) broadband IF terminations (`R25–R27`) and `100 nF` (`0402`) AC coupling (`C20–C22`)
- **3× IF Gain & Anti-Aliasing Stages (`U12, U13: MCP6002T`):**
  - Rail-to-rail inverting amplifiers (`R18–R20 = 680 Ω`, `R63–R65 = 33 kΩ || C56–C58 = 220 pF`, `48.5×` midband / `~36.9×` effective at `10 kHz`)
  - Passband: `2.34 kHz` HPF to `21.9 kHz` LPF, plus `470 Ω / 10 nF` post-filter (`33.9 kHz`)
  - Biased to `1.50 V` (`ADC_VREF / 2`) via `U13B`
- **Clean Analog Power & Precision Reference:**
  - `U14: AMS1117-3.3` fed directly from Pico `VBUS` (`+5V`, Pin 40) with `R69 (1 Ω) + C63 (22 µF MLCC)` for stable ESR and `C17 (100 nF)`
  - `U15: CJ431` shunt reference set to **`3.00 V`** (`R2 = 2 kΩ`, `R73 = 10 kΩ`, `R1 = 100 Ω`, `C68 = 22 µF`), tied to Pico `ADC_VREF` via `R12 (0 Ω)` bring-up isolation jumper

*(See [`PicoVNA Design Notes.md`](./PicoVNA%20Design%20Notes.md) for the full gain budget, dynamic-range calculations, and fixed-point DSP derivations.)*

---

## Raspberry Pi Pico Pinout (`A3`)

Compatible with **Raspberry Pi Pico**, **Pico 2**, **Pico W**, and **Pico 2 W**:

| Pico Pin | Signal | Net / Function |
| :---: | :--- | :--- |
| `6` | `GPIO4` | `/SDA` — `I2C0` data to `MS5351M` (`4.7 kΩ` pull-up to `+3.3VA`) |
| `7` | `GPIO5` | `/SCL` — `I2C0` clock to `MS5351M` (`4.7 kΩ` pull-up to `+3.3VA`) |
| `31` | `GPIO26 / ADC0` | `/ADC_REF` — Channel 1 Reference IF |
| `32` | `GPIO27 / ADC1` | `/ADC_S11` — Channel 2 Reflection ($S_{11}$) IF |
| `34` | `GPIO28 / ADC2` | `/ADC_S21` — Channel 3 Through ($S_{21}$) IF |
| `33` | `AGND` | Analog ground reference |
| `35` | `ADC_VREF` | `3.00 V` precision reference from `U15` (`CJ431`) |
| `40` | `VBUS` | `+5V` USB input feeding `U14` (`AMS1117-3.3`) |
| `3, 8, 13, 18, 23, 28, 38` | `GND` | Ground plane |

---

## PCB Stackup & Build / Assembly Notes

### Recommended PCB
- **4-Layer Stackup:** JLCPCB `JLC04161H-7628` (`1.6 mm` standard thickness: `Signal / GND / PWR / Signal`), unbroken solid GND on Layer 2 under all RF traces, `50 Ω` CPWG/microstrip traces with ground stitching vias.
- Keep `CLK0` (RF, `Y3` Pin 10) and `CLK1` (LO, `Y3` Pin 9) separated immediately with ground fill and a via fence between them.

### Non-JLCPCB / Hand-Soldered Parts (`DNP` at PCBA)
- **`T_B1` (Bridge Balun):** Fair-Rite **`BN-43-2402`** binocular core, hand-wound **2 turns** twisted bifilar `#30–#32 AWG` enameled wire. Keep leads `< 2–3 mm`.
- **`T4, T5, T6` (Mixer Transformers):** Fair-Rite **`BN-43-2402`**, hand-wound **`2T : 2+2T`** (center-tapped secondary) twisted enameled wire. Keep leads `< 2–3 mm`.
- **`J1, J2` (SMA Edge-Launch Connectors):** Kinghelm `KH-SMA-KE-Z` (LCSC `C504007`) — verify PCB thickness matches the `1.6 mm` edge-launch slot.

### Critical Assembly & Bring-Up Gotchas
1. **`SJ3` (`SJ1_LO_SEL`) Solder Jumper:**
   - **Pads `1–2` (Shared `CLK1`, default):** Required for normal operation and **mandatory above `112.5 MHz`** (the `MS5351M` datasheet restricts simultaneous outputs to at most 2 clocks `> 112.5 MHz`).
   - **Pads `2–3` (Split `CLK1 + CLK2`):** Optional A/B bench test mode for `300 kHz – 112.5 MHz` fundamental only.
   - *Note:* If `SJ3` is left open on the PCB footprint, `/LO_REF` is disconnected until you solder-bridge pads `1–2`.
2. **`U15` (`CJ431`, LCSC `C3113`) Pinout Warning:**
   - SOT-23 pinout is **`1 = REF, 2 = CAT, 3 = AN`**. Do **not** substitute a generic `TL431` or `CD431` without verifying its pinout—many have pins 1 and 2 swapped.
3. **Powering the Board:**
   - Because `U14` (`AMS1117-3.3`) is fed from `VBUS` (Pin 40) to preserve dropout headroom, power the board via the **Pico's USB connector** (do not power only via `VSYS`).
4. **First Power-On Check (`TP1–TP4`):**
   - `TP4` (`+5V`): `~4.75 – 5.25 V`
   - `TP3` (`+3.3VA`): `~3.30 V`
   - `TP1` (`ADC_VREF`): `~3.00 V` (check with a scope for any high-frequency ringing from `C68` on `CJ431`)
   - `TP2` (`ADC_VREF/2`): `~1.50 V`

---

## Firmware & DSP Overview

- **Dual-Core Fixed-Point Pipeline (Zero FPU Required):**
  - **DMA + Core 1:** Captures 3-channel round-robin ADC data at `480 kSPS` (`160 kSPS/ch`) and runs a single-pass `int64_t` meshed mixer-FIR using an exact **16-point Q15 NCO** (`160 kSPS / 10 kHz = 16`, zero phase-truncation spurs) pre-multiplied with a Hann window (or rectangular window spanning exact multiples of `0.5 ms` in 5th-harmonic mode).
  - **Core 0:** Drives `MS5351M` over `I2C0`, forces Pico SMPS PWM mode (`GPIO23 = 1` / `WL_GPIO1 = 1`) to suppress audio-band ripple, and serves the NanoVNA-Saver ASCII serial protocol over USB CDC.
- **Supported Commands:** `info`, `version`, `scan <f0> <f1> 101`, `frequencies`, `data 0`, `data 1`, `bandwidth <hz>`, `lomode <shared|split>`.

---

## Repository Structure

```text
PiPicoVNA/
├── PiPicoVNA.kicad_pro       # KiCad 10 project file
├── PiPicoVNA.kicad_sch       # Top-level schematic (+ oscillator, pads, channels, power, pico sub-sheets)
├── PicoVNA Design Notes.md   # Detailed engineering analysis, gain/DR math, & DSP notes
├── vna_schematic.svg         # Reference schematic diagram
├── vna_firmware_dsp.svg      # Firmware & DSP architecture diagram
└── README.md
```

---

## Credits & License

- **Design:** Rob Frohne — Walla Walla University
- **Host Software:** Compatible with [NanoVNA-Saver](https://github.com/NanoVNA-Saver/nanovna-saver)
- **License:** *(Add your preferred open-source hardware/software license here, e.g., CERN-OHL-P v2 / MIT)*