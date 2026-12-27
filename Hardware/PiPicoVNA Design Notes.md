# 2-Port Raspberry Pi Pico Vector Network Analyzer (VNA)
## System Design Description & Engineering Analysis

---

## 1. Project Overview: What Is a VNA and How Does Ours Work?

A **Vector Network Analyzer (VNA)** measures how an RF circuit or transmission line responds to sine-wave signals across frequency—not just **how much** signal reflects or passes through (**magnitude**), but also **how much it is delayed or phase-shifted** (**phase**). Specifically, our 2-port VNA measures two complex ratios called **S-parameters**:

* **$S_{11}$ (Reflection Coefficient at Port 1):** The ratio of the wave *reflected back* from your Device Under Test (DUT) to the wave *sent into* it:
  $$S_{11} = \Gamma = \frac{V_{\text{reflected}}}{V_{\text{incident}}} = \frac{Z_{\text{DUT}} - Z_0}{Z_{\text{DUT}} + Z_0} \qquad (Z_0 = 50\,\Omega)$$
  From $S_{11}$, we can plot **Return Loss**, **VSWR**, **Smith Charts** (complex impedance $R + jX$), and **Time Domain Reflectometry (TDR)** (locating faults and measuring cable lengths!).
* **$S_{21}$ (Transmission Coefficient from Port 1 to Port 2):** The ratio of the wave *emerging from* the DUT into Port 2 to the wave *sent into* Port 1:
  $$S_{21} = \frac{V_{\text{through}}}{V_{\text{incident}}}$$
  This lets us measure filter frequency responses, coax cable attenuation, and delay.

### Why Can't the Pico Measure 100 MHz Directly?
The Raspberry Pi Pico's Analog-to-Digital Converter (ADC) samples at `500 kSPS` (500,000 samples per second)—way too slow to digitize a `100 MHz` or `500 MHz` RF signal directly.

Instead, we use **heterodyne down-conversion (mixing)**, the exact same trick used in radio and radar:
1. Our clock chip (`MS5351M`) generates an **RF test signal** at $f_{\text{RF}}$ (for example, `100.000 MHz`).
2. Simultaneously, it generates a **Local Oscillator (LO)** signal shifted by a tiny fixed offset $f_{\text{IF}} = 10\text{ kHz}$ (for example, `100.010 MHz`).
3. Inside a **diode mixer**, multiplying these two signals together creates sum ($f_{\text{LO}} + f_{\text{RF}}$) and difference ($f_{\text{LO}} - f_{\text{RF}}$) frequencies. We shunt the high-frequency sum to ground with a small RF bypass capacitor and keep the **$10\text{ kHz}$ audio-frequency difference tone** (the **Intermediate Frequency**, or **IF**).
4. **Crucial property:** Mixing preserves both the **amplitude** and **relative phase** of the original `100 MHz` RF signal—just shifted down to a slow `10 kHz` tone that our Pico ADC can easily measure!

### Why Do We Need Three Channels (`REF`, `S11`, `S21`)?
Every time the `MS5351M` hops to a new frequency, its internal PLL wakes up at an arbitrary, unknown starting phase. If we only measured `Reflect` (`S11`) and `Through` (`S21`), the phase would scramble randomly at every frequency point.

By adding a **Reference (`REF`) channel** that samples the stimulus directly and mixes it with the *exact same LO*, any arbitrary synthesizer phase $\phi_{\text{RF}} - \phi_{\text{LO}}$ appears equally in all three channels and **cancels out completely** when the Pico divides them:
$$S_{11,\text{raw}} = \frac{\tilde{V}_{\text{S11}}}{\tilde{V}_{\text{ref}}}, \qquad S_{21,\text{raw}} = \frac{\tilde{V}_{\text{S21}}}{\tilde{V}_{\text{ref}}}$$

### Offloading the Math & Plots to NanoVNA-Saver
Rather than adding an LCD screen, touchscreen, and calibration UI to our PCB, the Pico sends raw `(Re, Im)` ratios over USB to **NanoVNA-Saver** on a PC. NanoVNA-Saver handles:
* **SOLT Calibration** (Short, Open, Load, Through error-term removal)
* **Smith Charts, VSWR, LogMag, Phase, Group Delay**
* **TDR (Time Domain Reflectometry)** via Inverse FFT—turning frequency sweeps directly into distance-vs-impedance plots for your transmission line labs.

---

## 2. System Block Diagrams & Hardware Overview

*(Save the SVG code blocks from Section 8 as `vna_schematic.svg` and `vna_firmware_dsp.svg` to view them inline here.)*

* **Hardware Schematic:** ![2-Port Pico VNA Reference Schematic](./vna_schematic.svg)
* **Firmware & DSP Pipeline:** ![Pico VNA Firmware & DSP Architecture](./vna_firmware_dsp.svg)

---

## 3. Analog & RF Subsystem Design

### 3.1 RF & LO Synthesizer (`Y3: MS5351M` + `X2: 25 MHz`)
The `MS5351M` is an I2C-controlled dual-PLL clock generator (`0x60`) that outputs `3.3 Vpp` square waves up to `200 MHz` (fundamental), decoupled right at Pins 1 (`VDD`) and 7 (`VDDO`) with `C12, C13 = 100 nF (0402)`. `X2` is a `25 MHz` SMD-3225 crystal (`12 pF` load, `X322525MOB4SI`).
* **`CLK0` (`PLLA`)** generates the RF stimulus ($f_{\text{RF}}$) through `C7 = 100 nF (0402)`.
* **`CLK1` (`PLLB`)** generates the LO ($f_{\text{LO}}$) through `C8 = 100 nF (0402)`.
* **Selectable `CLK2` Test Jumper (`SJ3: SJ1_LO_SEL`):**
  * **Pads 1–2 (Shared `CLK1`, default):** `CLK1` drives all three mixers; `CLK2` is powered down. Guarantees identical LO phase across all channels down to `5 kHz` and is **mandatory above `112.5 MHz`**.
  * **Pads 2–3 (Split `CLK1 + CLK2`):** `CLK2` (via `C9 = 100 nF`) drives `CH 1 (REF)` alone while `CLK1` drives `CH 2` and `CH 3`. Gives stronger LO drive and reduces external trace coupling between `REF` and `S11`. In firmware, `CLK1` and `CLK2` must share `PLLB` with identical even-integer dividers (`MS1 = MS2`) and reset `PLLB` (`Reg 177 = 0x80`) on band changes (valid from `~300 kHz` up to `112.5 MHz`).
  * **Datasheet Limit (>112.5 MHz):** Per the `MS5351M` datasheet (Table 3, Note 1), *only 2 clocks above `112.5 MHz` may be output simultaneously*. Therefore, Split LO (`2–3`) is only valid below `112.5 MHz` fundamental; Shared LO (`1–2`) must be used above `112.5 MHz` (including 3rd/5th-harmonic sweeps in UHF).

#### Extending Range Above 200 MHz Using Odd Harmonics
Because `CLK0` and `CLK1` are **square waves**, a Fourier series shows they contain strong **odd harmonics** ($3\times, 5\times, 7\times$):
$$v_{\text{sq}}(t) = \frac{4A}{\pi}\left(\sin(\omega t) + \frac{1}{3}\sin(3\omega t) + \frac{1}{5}\sin(5\omega t) + \cdots\right)$$

To measure a DUT at a target frequency $f_{\text{target}} > 200\text{ MHz}$ using the $n^{\text{th}}$ odd harmonic ($n \in \{1, 3, 5\}$) while keeping our IF fixed at $f_{\text{IF}} = 10\text{ kHz}$, we set:
$$f_{\text{RF}} = \frac{f_{\text{target}}}{n}, \qquad f_{\text{LO}} = f_{\text{RF}} + \frac{f_{\text{IF}}}{n}$$

For $n = 3$ (`200–600 MHz`, $f_{\text{IF}} = 10\text{ kHz}$, $\Delta f = 3.333\text{ kHz}$):
* **1st harmonic ($1\times$)** mixes to **$3.333\text{ kHz}$**
* **3rd harmonic ($3\times$)** mixes to **$10.000\text{ kHz}$** *(our target!)*
* **5th harmonic ($5\times$)** mixes to **$16.667\text{ kHz}$**

For $n = 5$ (`600–900 MHz`, $f_{\text{fund}} = 120\text{–}180\text{ MHz}$—stays inside the `MS5351M` `200 MHz` spec!):
* With $f_{\text{IF}} = 10\text{ kHz}$ ($\Delta f = 2.0\text{ kHz}$), the unwanted `1×` fundamental beat lands at `2.0 kHz` (only `-3.7 dB` below the `2.34 kHz` HPF corner) and `3×` lands at `6.0 kHz`. Firmware **must** integrate over an exact integer number of `2.0 kHz` cycles (multiples of `0.5 ms`) with a rectangular window so `2 kHz` and `6 kHz` sit on exact DFT nulls.
* *Optional firmware trick for `5×`:* Setting $f_{\text{IF}(5\times)} = 2.0\text{–}3.0\text{ kHz}$ ($\Delta f = 400\text{–}600\text{ Hz}$) pushes the strong `1×` beat down to `400–600 Hz`, where the existing `C20–C22 / R18–R20` (`2.34 kHz`) high-pass filter attenuates it by **`-12 to -15.5 dB`**—at the expense of a longer capture window (`1.67–2.5 ms` minimum per cycle) and closer `PLLA`/`PLLB` VCO spacing.

---

### 3.2 Resistive Attenuator Pads & Delta Splitter (`0402`, 50 Ω Match)
We place `0402` resistive **Pi attenuator pads** and a **`6 dB` delta splitter** between `CLK0` and the mixers:
1. **Input Pi Pad (`R7/R15/R13` = `150 Ω / 33 Ω / 150 Ω`):** Forces the splitter to see a clean $50\,\Omega$ source regardless of CMOS output impedance (`5.7 dB` loss).
2. **`6 dB` Delta Splitter (`R14/R16/R17` = `3 × 51 Ω`):** Symmetrically splits RF to the `Ref` pad and the Wheatstone bridge with **`6.1 dB` loss** and much better `REF`-to-bridge isolation than a bare wire tee.
3. **Ref Pi Pad (`R6/R21/R8` = `100 Ω / 75 Ω / 100 Ω`):** `10.3 dB` loss to match the `REF` mixer input level to the `S11` and `S21` paths.
4. **Thru Pi Pad (`R3/R5/R4` = `120 Ω / 47 Ω / 120 Ω`):** `7.35 dB` loss (`48.8 Ω` match) behind `J2` (`DUT_S21_SMA`) and DC-blocking cap `C2 = 100 nF (0402, 16 V)`.

---

### 3.3 Wheatstone Directional Bridge (`R9, R10, R11 = 51 Ω` + `T_B1`)
Instead of an expensive microwave directional coupler, we measure $S_{11}$ using a classic **Wheatstone bridge**:
* Three arms are fixed $51\,\Omega$ (`1%`, `0402`) resistors; the fourth arm is **Port 1 (`J1: DUT_S11_SMA`)**, DC-blocked by `C3 = 100 nF (0402, 16 V)`. *(Max DC voltage on `J1`/`J2` is `<16 V` unless upgraded to 50 V caps.)*
* When $Z_{\text{DUT}} = 50\,\Omega$, the voltage at `NODE_DUT` equals the voltage at `NODE_REF` ($V_{\text{in}}/2$), so the differential voltage across the bridge is **$0\text{ V}$**!
* When $Z_{\text{DUT}} \ne 50\,\Omega$ (Open, Short, antenna, coax stub), a differential voltage proportional to $\Gamma = \frac{Z_{\text{DUT}} - 50}{Z_{\text{DUT}} + 50}$ appears across the bridge (`-12.04 dB` insertion loss for $|\Gamma| = 1$).
* **Why `T_B1` (`BN43-2402`, 2T bifilar balun)?** Neither bridge node is grounded, whereas our mixer expects a ground-referenced signal. `T_B1` converts that floating differential voltage into a single-ended signal (`S11`) referenced to PCB ground.

---

### 3.4 Single-Balanced Schottky Diode Mixers (`T4–T6` + `D5–D7: BAS70-04`)
Each channel uses a `BN43-2402` ferrite transformer (`2T : 2+2T` center-tapped secondary) and a `BAS70-04` dual series Schottky diode pair (`Pin 1 = A1`, `Pin 3 = Common`, `Pin 2 = K2`):
* **Channel assignments:**
  * **CH 1 (`REF`):** `T4` + `D5` + `C1` + `R25` + `C20`
  * **CH 2 (`S11 / REFL`):** `T5` + `D7` + `C10` + `R26` + `C21`
  * **CH 3 (`S21 / THRU`):** `T6` + `D6` + `C11` + `R27` + `C22`
* **Why `BAS70-04`?** Standard switching diodes (like `BAT54S` at `~10 pF`) have too much junction capacitance and short out UHF signals. `BAS70-04` has only **`~1.5–2.0 pF`**, allowing odd-harmonic mixing up toward `900 MHz`.
* **How it switches:** `CLK1`/`CLK2` drives the transformer primary through `R22–R24 = 33 Ω (0402)`. On the positive LO half-cycle, both diodes turn ON simultaneously, clamping `Pin 3` (`IF`) to the center tap (`RF`). On the negative LO half-cycle, both diodes turn OFF, disconnecting `Pin 3` from `RF`.
* **Why a Single `10 nF (0402)` RF Bypass (`C1, C10, C11`)—No Parallel `100 pF`?**
  * At `3.5 MHz`, `10 nF` has $X_C = 4.55\ \Omega \ll 51\ \Omega$ (vs. `45.5 Ω` for `1 nF`), improving low-band conversion gain by ~1.5 dB.
  * In an `0402` package (`~0.5 nH` ESL), `10 nF` stays monotonically low-impedance across the entire band (`0.6 Ω` at `200 MHz`, `1.6 Ω` at `500 MHz`, `2.8 Ω` at `900 MHz`) with **zero anti-resonance dips**. Adding a parallel `100 pF` cap creates a parallel LC anti-resonance peak (`~30–50 Ω`) right around `425–500 MHz`, so it was intentionally omitted.
  * At the `10 kHz` IF, `10 nF // 47.5 Ω` puts its pole at **`335 kHz`** (`-0.004 dB` at `10 kHz`).
* **Why `LO` is on the Transformer and `RF` is on the Center Tap (`CT`):**
  * `LO` and `RF` are only `10 kHz` apart—no filter can separate them. Putting `LO` on the balanced primary cancels `LO` leakage at `CT` (`RF`) and `Pin 3` (`IF`) by ~25–35 dB, and keeps `REF`'s RF signal from leaking backward onto the shared `LO` trace into `S11`.
  * Each mixer output terminates into **`R25–R27 = 51 Ω (0402)`** and AC-couples into its IF amplifier via **`C20–C22 = 100 nF (0402)`**.

---

### 3.5 IF Op-Amp & Anti-Aliasing Filter (`U12, U13: MCP6002T`)
* **Why `MCP6002T`?** On a single `3.3 V` supply, older op-amps (`LM324`/`LM358`) clip below `1.8 V` and suffer crossover distortion, while `TL072`/`NE5532` won't power up at `3.3 V`. The `MCP6002` is **rail-to-rail input and output** down to `1.8 V` (`1 MHz` GBWP, `C18/C19 = 100 nF 0402` local decoupling).
* **Channel assignments:** `U12A` = `REF`, `U12B` = `S11 / REFL`, `U13A` = `S21 / THRU`, `U13B` = `1.50 V` `V_BIAS` buffer.
* **Bandpass Response:** Each channel uses `C20–C22 = 100 nF` + `R18–R20 = 680 Ω` at the input, `R63–R65 = 33 kΩ || C56–C58 = 220 pF` in feedback, and a post-op-amp RC anti-aliasing filter `R66–R68 = 470 Ω` + `C59–C61 = 10 nF`:
  $$|G_{\text{mid}}| = \frac{33\text{ k}\Omega}{680\,\Omega} = \mathbf{48.5\times}\ (\mathbf{33.7\text{ dB}})$$
  $$f_{\text{HP}} = \frac{1}{2\pi \cdot 680\,\Omega \cdot 100\text{ nF}} = \mathbf{2.34\text{ kHz}}, \qquad f_{\text{LP1}} = \frac{1}{2\pi \cdot 33\text{ k}\Omega \cdot 220\text{ pF}} = \mathbf{21.9\text{ kHz}}, \qquad f_{\text{LP2}} = \frac{1}{2\pi \cdot 470\,\Omega \cdot 10\text{ nF}} = \mathbf{33.9\text{ kHz}}$$
  *(Accounting for the `MCP6002`'s `1 MHz` GBWP at noise gain `49.5` [~`20.2 kHz` pole] plus the filter corners, the effective net gain at `f_IF = 10 kHz` is **`~36.9×` [`31.3 dB`]**.)*
* **Mid-Rail Bias (`ADC_VREF/2 = 1.50 V`):** Because our `10 kHz` sine wave swings both positive and negative while the Pico ADC reads `0 V` to `+3.00 V`, we connect the `+` input of each op-amp to `U13B`'s buffered `1.50 V` virtual ground (`R71 = R72 = 10 kΩ`, bypassed by `C65 = 1 µF`).

---

### 3.6 Clean Power (`U14: AMS1117-3.3`) & Precision Reference (`U15: CJ431`)
* **`U14: AMS1117-3.3` LDO (from `VBUS`):** Powered directly from Pico **Pin 40 (`VBUS`, `5.0 V`)**—avoiding the `~0.35 V` Schottky drop of `VSYS` so `AMS1117-3.3` keeps full dropout headroom (`1.1 V` typ / `1.3 V` max)—and bypassed on input with `C62 = 10 µF` + `C23 = 100 nF (0402)`. Provides **~60–70 dB** ripple rejection for `+3.3VA`. *(Note: the board is strictly USB-powered via the Pico.)*
  * *Stability Rule:* `AMS1117` requires output capacitor ESR (`0.3–22 Ω`) to avoid oscillating, so `C63 = 22 µF` MLCC is placed in series with **`R69 = 1 Ω`**, alongside **`C17 = 100 nF (0402)`**.
* **`U15: CJ431` (`3.00 V` Shunt Reference) + `R12 = 0 Ω`:**
  * Set to **`3.00 V`** via `R2 = 2 kΩ` and `R73 = 10 kΩ`: $V_{\text{ref}} = 2.50\text{ V} \times (1 + 2\text{k}/10\text{k}) = \mathbf{3.00\text{ V}}$.
  * Fed from `+3.3VA` via **`R1 = 100 Ω`** (`~3.0 mA`), plus `~1.5 mA` through the Pico's internal `200 Ω` pull-up from `3V3` to `Pin 35 (ADC_VREF)`. Minus `~0.4 mA` in the divider strings, `U15` sinks **`~4.1 mA`** (comfortably above its `1 mA` minimum).
  * Bypassed directly by **`C68 = 22 µF` (1206 X5R)** (`R1 + C68` = `72 Hz` RC low-pass filter on top of `CJ431`'s `~0.2 Ω` dynamic impedance; verify on `TP1` with a scope during bring-up that `C68` doesn't cause ringing). `R12 = 0 Ω` acts as an isolation jumper for bring-up/testing.
  * *(Always verify the CJ/JSCJ `C3113` SOT-23 pinout: **`1=REF, 2=CAT, 3=AN`**—many generic `TL431`/`CD431` parts swap pins 1 and 2!)*
* **Pico `A3` Pin Assignments:**
  * `Pin 6 (GP4)` → `/SDA`, `Pin 7 (GP5)` → `/SCL` (`R36, R37 = 4.7 kΩ` to `+3.3VA`)
  * `Pin 31 (GP26 / ADC0)` → `/ADC_REF`
  * `Pin 32 (GP27 / ADC1)` → `/ADC_S11`
  * `Pin 34 (GP28 / ADC2)` → `/ADC_S21`
  * `Pin 35 (ADC_VREF)` → `3.0V`, `Pin 33 (AGND)` → `GND`, `Pin 40 (VBUS)` → `+5V`

---

## 4. Complete Gain Distribution Calculations

Useful conversions for a $50\,\Omega$ RF system:
$$P_{\text{dBm}} = 10\log_{10}\!\left(\frac{V_{\text{rms}}^2 / 50\,\Omega}{1\text{ mW}}\right), \qquad V_{\text{peak}} = \sqrt{2}\,V_{\text{rms}}, \qquad V_{\text{pp}} = 2\,V_{\text{peak}}$$

### Step-by-Step Signal Levels (Fundamental $n = 1$)
1. **Source (`Y3: MS5351M CLK0`):** A `3.3 Vpp` square wave driving a $50\,\Omega$ load (`~1.65 Vpp` loaded) has a fundamental peak amplitude of $\frac{4}{\pi}\cdot 0.825\text{ V} = 1.05\text{ V}_{\text{pk}}$ ($0.74\text{ V}_{\text{rms}} \approx \mathbf{+10.4\text{ dBm}}$, typically **$+9.0\text{ dBm}$** with real edge roll-off).
2. **After `5.7 dB` Input Pad (`150/33/150 Ω`) + `6.1 dB` Delta Splitter (`3 × 51 Ω`):**
   * Input pad: $+9.0 - 5.7 = +3.3\text{ dBm}$.
   * Delta splitter output (at both `REF` and `Bridge` arms): $+3.3 - 6.1 = \mathbf{-2.8\text{ dBm}}$.
3. **Path Losses to Each Mixer:**
   * **CH 1 (`REF`):** `10.3 dB` Pi pad (`100/75/100 Ω`) $\rightarrow$ **$-13.1\text{ dBm}$**.
   * **CH 2 (`S11 / REFL`, worst-case Open/Short $|\Gamma|=1$):** A $50\,\Omega$ Wheatstone bridge has `12.0 dB` insertion loss from input to `T_B1` output $\rightarrow$ **$-14.8\text{ dBm}$**.
   * **CH 3 (`S21 / THRU`, `0 dB` cable):** Port 1 receives `-6.0 dB` from the bridge, followed by the `7.35 dB` Thru pad (`120/47/120 Ω`) $\rightarrow$ **$-16.2\text{ dBm}$**.
4. **Mixer Conversion (`BAS70-04` into `51 Ω` IF Load):**
   * With `33 Ω` LO taps and `2T : 2+2T` transformers, `CLK1`/`CLK2` delivers `~7.5 dB` conversion loss on fundamental.
   * **CH 1 (`REF`) IF out:** $-13.1 - 7.5 = -20.6\text{ dBm} \implies 20.9\text{ mV}_{\text{rms}} = \mathbf{29.5\text{ mV}_{\text{pk}}}$.
   * **CH 2 (`S11`) IF out:** $-14.8 - 7.5 = -22.3\text{ dBm} \implies 17.2\text{ mV}_{\text{rms}} = \mathbf{24.3\text{ mV}_{\text{pk}}}$.
   * **CH 3 (`S21`) IF out:** $-16.2 - 7.5 = -23.7\text{ dBm} \implies 14.6\text{ mV}_{\text{rms}} = \mathbf{20.7\text{ mV}_{\text{pk}}}$.
5. **Op-Amp Output (`~36.9×` Effective Gain at `10 kHz`) vs. `3.00 Vpp` ADC Full Scale:**

| Stage | **CH 1 (`REF`)** | **CH 2 (`S11 / REFL`, $|\Gamma|=1$)** | **CH 3 (`S21 / THRU`, `0 dB`)** |
| :--- | :---: | :---: | :---: |
| **RF Power at Mixer** | $-13.1\text{ dBm}$ | $-14.8\text{ dBm}$ | $-16.2\text{ dBm}$ |
| **IF Out (into `51 Ω`)** | $-20.6\text{ dBm}$ ($29.5\text{ mV}_{\text{pk}}$) | $-22.3\text{ dBm}$ ($24.3\text{ mV}_{\text{pk}}$) | $-23.7\text{ dBm}$ ($20.7\text{ mV}_{\text{pk}}$) |
| **At `10 kHz` (`~36.9×` eff.)** | **`1.09 V_pk` (`2.18 Vpp`)** | **`0.90 V_pk` (`1.80 Vpp`)** | **`0.76 V_pk` (`1.53 Vpp`)** |
| **ADC Headroom (vs `3.00 Vpp`)** | **`2.8 dB` margin (No clip!)** | **`4.4 dB` margin (No clip!)** | **`5.9 dB` margin (No clip!)** |

* **What happens at 3rd/5th Odd Harmonics?**
  * At **3rd harmonic (`n = 3`, `200–600 MHz`)**, both RF and LO drop by `-9.5 dB` and mixer loss rises ~4–6 dB, dropping the ADC IF amplitude to **`~150–250 mVpp`** (~200–350 counts peak-to-peak).
  * At **5th harmonic (`n = 5`, `600–900 MHz`)**, total 5th-harmonic drop is roughly **`~35–44 dB`**, leaving **`~15–35 mVpp`** (~20–45 counts peak-to-peak) on `REF`—still measurable with coherent FIR averaging, though usable dynamic range is modest (~20–30 dB, best for antenna resonance / SWR checks).

---

## 5. Complete Dynamic Range Calculations

All noise and leakage floors below are referenced to ADC Full Scale (`dBFS`, where full scale is $3.00\text{ V}_{\text{pp}} = 1.061\text{ V}_{\text{rms}}$).

### 5.1 Raw ADC Signal-to-Noise Ratio ($\text{SNR}_{\text{raw}}$)
An ideal $N$-bit ADC has $\text{SNR} = 6.02\,N + 1.76\text{ dB}$. Real microcontroller ADCs lose ~2.5–3.3 bits to thermal noise and nonlinearity (**ENOB**):
* **Raspberry Pi Pico 1 (`RP2040`, $\approx 8.7\text{ ENOB}$):**
  $$\text{SNR}_{\text{raw, RP2040}} \approx 6.02(8.7) + 1.76 = \mathbf{54.1\text{ dB}}$$
* **Raspberry Pi Pico 2 (`RP2350`, $\approx 9.3\text{ ENOB}$, DNL bugs fixed):**
  $$\text{SNR}_{\text{raw, RP2350}} \approx 6.02(9.3) + 1.76 = \mathbf{57.7\text{ dB}}$$

### 5.2 Digital Processing Gain ($G_{\text{DSP}}$)
We run the Pico's round-robin ADC at `480 kSPS` total across 3 channels, giving **$f_s = 160{,}000\text{ SPS}$ per channel**.
Because the ADC takes **real-valued** samples, its noise spreads evenly from $0\text{ Hz}$ up to the Nyquist frequency:
$$B_{\text{Nyquist}} = \frac{f_s}{2} = 80{,}000\text{ Hz}$$

For a Hann window of duration $T$, the Equivalent Noise Bandwidth is $\text{ENBW} = 1.5 / T$:
* **`T = 32 ms`** (`M = 5,120` samples at `160 kSPS`), $\text{IFBW} = 1.5 / 0.032\text{ s} = \mathbf{46.9\text{ Hz}}$:
  $$G_{\text{DSP}} = 10\log_{10}\!\left(\frac{f_s / 2}{\text{IFBW}}\right) = 10\log_{10}\!\left(\frac{80{,}000}{46.9}\right) = \mathbf{32.3\text{ dB}}$$
* **`T = 50 ms`** (`M = 8,000` samples), $\text{IFBW} = \mathbf{30.0\text{ Hz}}$:
  $$G_{\text{DSP}} = 10\log_{10}\!\left(\frac{80{,}000}{30.0}\right) = \mathbf{34.3\text{ dB}}$$

### 5.3 Op-Amp Thermal Noise Check (`MCP6002`)
The `MCP6002` has input-referred voltage noise $e_n = 28\text{ nV}/\sqrt{\text{Hz}}$. At $G = 48.5$ and $\text{IFBW} = 46.9\text{ Hz}$:
$$V_{n,\text{out}} = e_n \cdot G \cdot \sqrt{\text{IFBW}} = 28\text{ nV}/\sqrt{\text{Hz}} \times 48.5 \times \sqrt{46.9\text{ Hz}} = \mathbf{9.30\,\mu\text{V}_{\text{rms}}}$$
$$20\log_{10}\!\left(\frac{9.30\times 10^{-6}\text{ V}}{1.061\text{ V}_{\text{rms, FS}}}\right) = \mathbf{-101.1\text{ dBFS}}$$
Even at `48.5×` gain, op-amp thermal noise is **>11 dB quieter than the ADC**—completely negligible!

### 5.4 Total System Dynamic Range Budget
| Noise / Error Floor Source | Level (Referred to Full Scale) | Notes |
| :--- | :---: | :--- |
| **Op-Amp Thermal Noise (`MCP6002`, `48.5×`)** | **$-101\text{ dBFS}$** | Negligible inside the narrow FIR passband |
| **RP2350 (Pico 2) ADC + DSP (`32 ms`)** | **$-90\text{ dBFS}$** | $57.7\text{ dB} + 32.3\text{ dB}$ |
| **RP2040 (Pico 1) ADC + DSP (`32 ms`)** | **$-86\text{ dBFS}$** | $54.1\text{ dB} + 32.3\text{ dB}$ (DNL spurs limit linearity slightly more) |
| **Single `MS5351M` Crosstalk + PCB** | **$-60\text{ to }-75\text{ dB}$** | **THE REAL BOTTLENECK!** RF leaks into LO inside `MS5351M` silicon |

**Key Engineering Takeaway:** Even with no FPU and a modest `12-bit` ADC, our fixed-point DSP pushes the ADC noise floor down to `-86 to -90 dBFS`. The actual limit on $S_{21}$ dynamic range is **RF-to-LO leakage inside the single `MS5351M` chip (`CLK0` pin 10 adjacent to `CLK1` pin 9) and across the PCB** (~`60–75 dB` below `200 MHz`, dropping to ~`45–60 dB` on 3rd harmonics and ~`20–30 dB` on 5th harmonics).

---

## 6. Firmware, NCO Design & Meshed Mixer-FIR DSP Pipeline

Because the `RP2040` has **no floating-point unit (FPU)**—only a single-cycle 32×32 hardware integer multiplier—we do all high-speed sample math in pure integer fixed-point.

### 6.1 What Is an NCO, and How Many Bits & Table Entries Do We Need?

Inside the microcontroller, we multiply our `10 kHz` ADC signal by pure digital $\cos(2\pi f_{\text{IF}} t)$ and $\sin(2\pi f_{\text{IF}} t)$ reference waves to extract its in-phase ($I$) and quadrature ($Q$) components. The digital block that generates those sine and cosine values is called a **Numerically Controlled Oscillator (NCO)**.

Normally, an NCO uses:
1. A **Phase Accumulator** (e.g., 32 bits wide) that adds a fixed step $\Delta\phi$ on every ADC sample (`phase += phase_inc`), wrapping cleanly at $2^{32}$ ($360^\circ$).
2. A **Lookup Table (LUT)** of length $L = 2^P$ indexed by the top $P$ phase bits, storing $\cos/\sin$ values quantized to $B$ bits of amplitude.

#### 1) Amplitude Bit Depth ($B$)
Quantizing $\cos/\sin$ to $B$ signed bits adds quantization noise and harmonic spurs bounded by:
$$\text{SNR}_{\text{NCO, amp}} \approx 6.02\,B + 1.76\text{ dB}, \qquad \text{Worst-Case Spur} \approx -6.02\,B\text{ dBc}$$
* With `8-bit` (`int8_t`): $\text{SNR} \approx 49.9\text{ dB}$, spurs around `-48 dBc` (not enough!).
* To clear `-90 dBFS`: $6.02 B + 1.76 \ge 90 \implies B \ge 14.7 \implies \mathbf{B = 16\text{ bits}}$ (`int16_t` Q15, range `-32767..+32767`, giving **`98.1 dB`** SNR—and just as fast as `int8_t` on the `RP2040`).

#### 2) Phase Bits ($P$) and Lookup Table Size ($L = 2^P$)
In a general NCO, truncating phase to $P$ bits creates spurs at $-6.02\,P\text{ dBc}$.
* **Our Smart Shortcut (`160 kSPS / 10 kHz = 16`):**
  With $f_s = 160{,}000\text{ SPS}$ and $f_{\text{IF}} = 10{,}000\text{ Hz}$, the ratio $f_s / f_{\text{IF}} = \mathbf{16}$ is an **exact integer** ($360^\circ / 16 = 22.5^\circ$ per sample):
  * **Phase truncation error = `0` (exact zero spurs!)**
  * **Raw NCO LUT size = only `16` entries** (`32 bytes` each for `cos` and `sin`).

---

### 6.2 Meshing the NCO and FIR Filter Into One Loop (Why No Multistage Comb Filter?)

A textbook SDR often mixes at `160 kSPS`, runs a **multistage CIC comb filter** to decimate down to `1 kSPS`, and then runs an **FIR filter**. We skip the multistage comb filter completely because:
1. A VNA does **not** need a continuous `1 kSPS` audio stream—we only want **one single complex phasor** at the end of a `16–32 ms` dwell.
2. The `RP2040` has a single-cycle hardware multiplier, so running `480,000` MACs/sec (`160 kSPS × 3 ch`) directly at full rate uses `<10%` of one core.
3. A single-stage **Hann** (or **Blackman**) FIR computed directly at `160 kSPS` has **zero passband droop** and far better sidelobe rejection (`>75–130 dB` at odd-harmonic spurs) than a 3-stage CIC comb, while our `21.9 kHz` / `33.9 kHz` analog LPFs prevent high-frequency aliasing.

By pre-multiplying our `M`-sample window $w[n]$ with our exact `16`-point `Q15` NCO at startup (or whenever `bandwidth` changes), we create two **`M`-entry `int16_t` tables** (`M = 5,120` for `32 ms` $\rightarrow$ `20.48 KB` total RAM, <8% of `RP2040` SRAM):
$$C[n] = w[n]\cos\!\left(\frac{2\pi \cdot 10\text{ kHz} \cdot n}{160\text{ kHz}}\right), \qquad S[n] = w[n]\sin\!\left(\frac{2\pi \cdot 10\text{ kHz} \cdot n}{160\text{ kHz}}\right)$$
*(In 5th-harmonic mode, use a rectangular window spanning an exact integer number of `f_IF / 5` cycles—multiples of `0.5 ms` at `f_IF = 10 kHz`—so the huge `1×` [`2 kHz`] and `3×` [`6 kHz`] beats fall on exact DFT nulls!)*

---

### 6.3 Two-Core Firmware Execution

1. **Core 0 (Control & Protocol):**
   * Forces SMPS PWM mode at startup (`GPIO23 = 1` on Pico/Pico 2; `WL_GPIO1 = 1` on Pico 2 W) to eliminate audio-band switching ripple.
   * Parses NanoVNA-Saver ASCII commands over USB CDC (`info`, `version`, `scan <f0> <f1> 101`, `frequencies`, `data 0`, `data 1`, `bandwidth <hz>`, `lomode <shared|split>`).
   * Programs `Y3` (`MS5351M`) over `I2C0` (`GP4/GP5`), waits `1.5 ms` for PLL + `22 kHz` LPF settling, triggers Core 1, and emits `ch>` within `~1.8–3.5 s` per 101-point segment.

2. **DMA + Core 1 (Single-Pass Meshed Mixer-FIR):**
   * **Step 1 (ADC + DMA):** Runs round-robin across `ADC0 (REF)`, `ADC1 (S11)`, `ADC2 (S21)` at `480 kSPS` (`DIV = 99` on `48 MHz` = `160 kSPS/ch`), filling DMA buffers with zero CPU overhead.
   * **Step 2 (Single-Pass Integer MAC):** Subtracts the mid-scale ADC offset (`2048`) and accumulates all 3 channels into `int64_t` registers (preventing `int32_t` overflow across `5,120` products):
     $$I_c = \sum_{n=0}^{M-1} x_c[n]\,C[n], \qquad Q_c = \sum_{n=0}^{M-1} x_c[n]\,S[n]$$
   * **Step 3 (Complex Ratio):** Converts only the final 3 phasors per frequency point to `float` and computes:
     $$S_{11} = \frac{I_1 + jQ_1}{I_0 + jQ_0}, \qquad S_{21} = \frac{I_2 + jQ_2}{I_0 + jQ_0}$$
     *(The fixed `2.08 µs` / `7.5°` round-robin sampling skew between adjacent ADC channels at `10 kHz` is constant and automatically removed by SOLT calibration.)*

---

## 7. 4-Layer PCB Layout Guidelines & Lab Goals

* **Use JLCPCB `JLC04161H-7628` 4-Layer Stackup (`Sig / GND / PWR / Sig`):** Keep Layer 2 as a solid, unbroken ground plane under all RF traces. Calculate your $50\,\Omega$ microstrip / CPWG trace width from JLCPCB's published dielectric thickness and add **ground stitching vias** alongside RF lines, around the Directional Bridge, and at `C1, C10, C11` (`0402 10 nF`).
* **Keep `CLK0` (RF) and `CLK1/CLK2` (LO) Isolated:** `CLK0` (Pin 10) and `CLK1` (Pin 9) are adjacent on `MS5351M`. Place `C12, C13` (`0402 100 nF`) tight to Pins 1 and 7, route RF and LO away from each other immediately, and drop a ground via fence between them.
* **Keep `U15` (`CJ431`) Close to Pico `ADC_VREF`:** Group `U15`, `C68`, `R2/R73`, and `R71/R72/C65` right beside Pico Pin 35 (`ADC_VREF`) and Pin 33 (`AGND`), letting `R1` (`100 Ω`) span the distance from `U14` (`AMS1117-3.3`).
* **Keep `BN43-2402` Leads Short:** Twist bifilar/trifilar windings tightly and keep leads `< 2–3 mm` to pads to preserve UHF performance.
* **What You Will Measure in Transmission Line Labs:**
  * Build DIY Open / Short / `50 Ω` Load calibration standards and compare them to commercial kits up to `600+ MHz`.
  * Measure coax cable velocity factor ($v_p$) and attenuation from $S_{11}$ phase slope and NanoVNA-Saver's **TDR** plot.
  * Design and test quarter-wave stubs and impedance-matching networks directly on the Smith Chart!

---

## 8. Embedded Vector Graphics (Save as `.svg` Files)

### `vna_schematic.svg`

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1520 990" width="1520" height="990" font-family="Inter, Segoe UI, Arial, sans-serif">
  <defs>
    <g id="gnd">
      <line x1="0" y1="0" x2="0" y2="7" stroke="#0f172a" stroke-width="1.5"/>
      <line x1="-8" y1="7" x2="8" y2="7" stroke="#0f172a" stroke-width="1.5"/>
      <line x1="-5" y1="11" x2="5" y2="11" stroke="#0f172a" stroke-width="1.5"/>
      <line x1="-2.5" y1="15" x2="2.5" y2="15" stroke="#0f172a" stroke-width="1.5"/>
    </g>
    <g id="v33">
      <line x1="0" y1="0" x2="0" y2="-10" stroke="#b45309" stroke-width="1.6"/>
      <line x1="-9" y1="-10" x2="9" y2="-10" stroke="#b45309" stroke-width="2"/>
      <text x="0" y="-14" text-anchor="middle" font-size="9" font-weight="700" fill="#b45309">+3.3VA</text>
    </g>
    <g id="res-h">
      <line x1="0" y1="0" x2="4" y2="0" stroke="#0f172a" stroke-width="1.4"/>
      <rect x="4" y="-4" width="20" height="8" fill="#ffffff" stroke="#0f172a" stroke-width="1.4"/>
      <line x1="24" y1="0" x2="28" y2="0" stroke="#0f172a" stroke-width="1.4"/>
    </g>
    <g id="res-v">
      <line x1="0" y1="0" x2="0" y2="4" stroke="#0f172a" stroke-width="1.4"/>
      <rect x="-4" y="4" width="8" height="20" fill="#ffffff" stroke="#0f172a" stroke-width="1.4"/>
      <line x1="0" y1="24" x2="0" y2="28" stroke="#0f172a" stroke-width="1.4"/>
    </g>
    <g id="cap-h">
      <line x1="0" y1="0" x2="7" y2="0" stroke="#0f172a" stroke-width="1.4"/>
      <line x1="7" y1="-7" x2="7" y2="7" stroke="#0f172a" stroke-width="1.8"/>
      <line x1="11" y1="-7" x2="11" y2="7" stroke="#0f172a" stroke-width="1.8"/>
      <line x1="11" y1="0" x2="18" y2="0" stroke="#0f172a" stroke-width="1.4"/>
    </g>
    <g id="cap-v">
      <line x1="0" y1="0" x2="0" y2="7" stroke="#0f172a" stroke-width="1.4"/>
      <line x1="-7" y1="7" x2="7" y2="7" stroke="#0f172a" stroke-width="1.8"/>
      <line x1="-7" y1="11" x2="7" y2="11" stroke="#0f172a" stroke-width="1.8"/>
      <line x1="0" y1="11" x2="0" y2="18" stroke="#0f172a" stroke-width="1.4"/>
    </g>
    <g id="schottky-r">
      <line x1="0" y1="0" x2="5" y2="0" stroke="#0f172a" stroke-width="1.4"/>
      <polygon points="5,-5 5,5 14,0" fill="#ffffff" stroke="#0f172a" stroke-width="1.4"/>
      <polyline points="12,-5 14,-5 14,5 16,5" fill="none" stroke="#0f172a" stroke-width="1.4"/>
      <line x1="14" y1="0" x2="20" y2="0" stroke="#0f172a" stroke-width="1.4"/>
    </g>
    <g id="schottky-l">
      <line x1="0" y1="0" x2="6" y2="0" stroke="#0f172a" stroke-width="1.4"/>
      <polyline points="8,-5 6,-5 6,5 4,5" fill="none" stroke="#0f172a" stroke-width="1.4"/>
      <polygon points="15,-5 15,5 6,0" fill="#ffffff" stroke="#0f172a" stroke-width="1.4"/>
      <line x1="15" y1="0" x2="20" y2="0" stroke="#0f172a" stroke-width="1.4"/>
    </g>
    <g id="mixer-if-core">
      <rect x="8" y="34" width="54" height="114" rx="4" fill="#ffffff" stroke="#cbd5e1" stroke-width="1" stroke-dasharray="3,2"/>
      <line x1="26" y1="40" x2="26" y2="140" stroke="#0f172a" stroke-width="1.4"/>
      <line x1="30" y1="40" x2="30" y2="140" stroke="#0f172a" stroke-width="1.4"/>
      <path d="M 10 114 L 22 114 A 3.5 3.5 0 0 1 22 121 A 3.5 3.5 0 0 1 22 128 A 3.5 3.5 0 0 1 22 135 A 3.5 3.5 0 0 1 22 142 L 10 142" fill="none" stroke="#4f46e5" stroke-width="1.5"/>
      <circle cx="18" cy="117" r="1.8" fill="#4f46e5"/>
      <use href="#gnd" x="10" y="142"/>
      <path d="M 56 44 L 34 44 A 4 4 0 0 0 34 52 A 4 4 0 0 0 34 60 A 4 4 0 0 0 34 68 A 4 4 0 0 0 34 76 A 4 4 0 0 0 34 84 A 4 4 0 0 0 34 92 L 56 92" fill="none" stroke="#2563eb" stroke-width="1.5"/>
      <circle cx="38" cy="47" r="1.8" fill="#2563eb"/>
      <circle cx="34" cy="68" r="2.3" fill="#2563eb"/>
      <line x1="34" y1="68" x2="0" y2="68" stroke="#2563eb" stroke-width="1.5"/>
      <rect x="68" y="34" width="66" height="68" rx="4" fill="#ecfeff" stroke="#0891b2" stroke-width="1.2"/>
      <line x1="56" y1="44" x2="76" y2="44" stroke="#0f172a" stroke-width="1.4"/>
      <text x="63" y="40" font-size="8.5" font-weight="600" fill="#475569">1</text>
      <use href="#schottky-r" x="76" y="44"/>
      <line x1="56" y1="92" x2="76" y2="92" stroke="#0f172a" stroke-width="1.4"/>
      <text x="63" y="88" font-size="8.5" font-weight="600" fill="#475569">2</text>
      <use href="#schottky-l" x="76" y="92"/>
      <line x1="96" y1="44" x2="118" y2="44" stroke="#0f172a" stroke-width="1.4"/>
      <line x1="96" y1="92" x2="118" y2="92" stroke="#0f172a" stroke-width="1.4"/>
      <line x1="118" y1="44" x2="118" y2="92" stroke="#0f172a" stroke-width="1.4"/>
      <circle cx="118" cy="68" r="2.5" fill="#0d9488"/>
      <text x="123" y="63" font-size="8.5" font-weight="700" fill="#155e75">3</text>
      <line x1="118" y1="68" x2="210" y2="68" stroke="#0d9488" stroke-width="1.5"/>
      <circle cx="146" cy="68" r="2.2" fill="#0d9488"/>
      <use href="#cap-v" x="146" y="68"/>
      <use href="#gnd" x="146" y="86"/>
      <text x="155" y="82" font-size="8" fill="#334155">10nF</text>
      <circle cx="182" cy="68" r="2.2" fill="#0d9488"/>
      <use href="#res-v" x="182" y="68"/>
      <use href="#gnd" x="182" y="96"/>
      <text x="188" y="86" font-size="8" font-weight="600" fill="#334155">51Ω</text>
      <use href="#cap-h" x="210" y="68"/>
      <text x="219" y="58" text-anchor="middle" font-size="8.5" fill="#334155">100nF</text>
      <line x1="228" y1="68" x2="250" y2="68" stroke="#0d9488" stroke-width="1.5"/>
      <use href="#res-h" x="250" y="68"/>
      <text x="264" y="60" text-anchor="middle" font-size="8.5" fill="#334155">680Ω</text>
      <line x1="278" y1="68" x2="326" y2="68" stroke="#0d9488" stroke-width="1.5"/>
      <polygon points="326,56 326,102 378,79" fill="#ecfdf5" stroke="#059669" stroke-width="1.7"/>
      <text x="331" y="72" font-size="11" font-weight="700" fill="#065f46">−</text>
      <text x="330" y="94" font-size="11" font-weight="700" fill="#065f46">+</text>
      <polyline points="326,90 306,90 306,114" fill="none" stroke="#d97706" stroke-width="1.4"/>
      <circle cx="306" cy="114" r="2.5" fill="#d97706"/>
      <text x="306" y="128" text-anchor="middle" font-size="8.5" font-weight="700" fill="#b45309">V_BIAS</text>
      <circle cx="310" cy="68" r="2.2" fill="#0d9488"/>
      <polyline points="310,68 310,28 336,28" fill="none" stroke="#0f172a" stroke-width="1.3"/>
      <use href="#res-h" x="336" y="28"/>
      <text x="350" y="21" text-anchor="middle" font-size="8.5" fill="#334155">33kΩ</text>
      <polyline points="310,48 341,48" fill="none" stroke="#0f172a" stroke-width="1.3"/>
      <use href="#cap-h" x="341" y="48"/>
      <text x="350" y="41" text-anchor="middle" font-size="8" fill="#334155">220pF</text>
      <polyline points="359,48 388,48" fill="none" stroke="#0f172a" stroke-width="1.3"/>
      <polyline points="364,28 388,28 388,79" fill="none" stroke="#0f172a" stroke-width="1.3"/>
      <circle cx="388" cy="79" r="2.2" fill="#0d9488"/>
      <line x1="378" y1="79" x2="398" y2="79" stroke="#0d9488" stroke-width="1.6"/>
      <use href="#res-h" x="398" y="79"/>
      <text x="412" y="71" text-anchor="middle" font-size="8.5" fill="#334155">470Ω</text>
      <line x1="426" y1="79" x2="458" y2="79" stroke="#0d9488" stroke-width="1.6"/>
      <circle cx="440" cy="79" r="2.2" fill="#0d9488"/>
      <use href="#cap-v" x="440" y="79"/>
      <use href="#gnd" x="440" y="97"/>
      <text x="448" y="93" font-size="8" fill="#334155">10nF</text>
    </g>
  </defs>

  <rect width="1520" height="990" fill="#ffffff"/>
  <rect x="10" y="10" width="1500" height="970" fill="none" stroke="#cbd5e1" stroke-width="1.5"/>

  <text x="26" y="34" font-size="18" font-weight="700" fill="#0f172a">
    2-Port Pico VNA — Full Reference Schematic (with SJ3 Shared/Split LO Solder Jumper)
  </text>
  <text x="26" y="52" font-size="11.5" fill="#475569">
    Y3: MS5351M  •  SJ3: LO Select  •  D5–D7: BAS70-04  •  T_B1, T4–T6: BN43-2402  •  U12, U13: MCP6002T  •  U14: AMS1117-3.3  •  U15: CJ431 (3.00 V)
  </text>

  <!-- ZONE 1: SYNTHESIZER + SJ3 -->
  <rect x="22" y="68" width="350" height="376" rx="6" fill="#f8fafc" stroke="#cbd5e1" stroke-width="1"/>
  <text x="34" y="86" font-size="11" font-weight="700" fill="#1e3a8a">1. SYNTHESIZER (Y3) &amp; LO JUMPER (SJ3)</text>

  <rect x="118" y="126" width="140" height="250" rx="5" fill="#eff6ff" stroke="#1d4ed8" stroke-width="1.8"/>
  <text x="188" y="145" text-anchor="middle" font-size="12.5" font-weight="700" fill="#1e3a8a">Y3: MS5351M</text>
  <text x="188" y="159" text-anchor="middle" font-size="9" fill="#475569">MSOP-10 (I2C 0x60)</text>
  <line x1="118" y1="166" x2="258" y2="166" stroke="#bfdbfe" stroke-width="1"/>

  <text x="125" y="186" font-size="9.5" fill="#0f172a">1  VDD</text>
  <text x="125" y="218" font-size="9.5" fill="#0f172a">2  XA</text>
  <text x="125" y="244" font-size="9.5" fill="#0f172a">3  XB</text>
  <text x="125" y="314" font-size="9.5" fill="#0f172a">7  VDDO</text>
  <text x="125" y="356" font-size="9.5" fill="#0f172a">8  GND</text>

  <text x="251" y="186" text-anchor="end" font-size="9.5" font-weight="600" fill="#1d4ed8">CLK0  10</text>
  <text x="251" y="226" text-anchor="end" font-size="9.5" font-weight="600" fill="#4f46e5">CLK1   9</text>
  <text x="251" y="275" text-anchor="end" font-size="9.5" font-weight="600" fill="#4f46e5">CLK2   6</text>
  <text x="251" y="318" text-anchor="end" font-size="9.5" fill="#0f172a">SCL    4</text>
  <text x="251" y="348" text-anchor="end" font-size="9.5" fill="#0f172a">SDA    5</text>

  <rect x="34" y="206" width="24" height="40" fill="#eff6ff" stroke="#2563eb" stroke-width="1.4"/>
  <line x1="41" y1="216" x2="41" y2="236" stroke="#0f172a" stroke-width="1.5"/>
  <rect x="44" y="215" width="4" height="22" fill="#2563eb"/>
  <line x1="51" y1="216" x2="51" y2="236" stroke="#0f172a" stroke-width="1.5"/>
  <text x="46" y="199" text-anchor="middle" font-size="9.5" font-weight="700" fill="#1e3a8a">X2</text>
  <text x="56" y="259" text-anchor="middle" font-size="8.5" fill="#334155">25.000 MHz</text>
  <text x="56" y="270" text-anchor="middle" font-size="8" fill="#64748b">(12 pF Load)</text>
  <line x1="58" y1="215" x2="118" y2="215" stroke="#0f172a" stroke-width="1.3"/>
  <line x1="58" y1="241" x2="118" y2="241" stroke="#0f172a" stroke-width="1.3"/>

  <line x1="118" y1="183" x2="54" y2="183" stroke="#b45309" stroke-width="1.5"/>
  <circle cx="86" cy="183" r="2.2" fill="#b45309"/>
  <line x1="86" y1="183" x2="86" y2="132" stroke="#b45309" stroke-width="1.5"/>
  <use href="#v33" x="86" y="132"/>
  <use href="#cap-v" x="54" y="156"/>
  <line x1="54" y1="174" x2="54" y2="183" stroke="#0f172a" stroke-width="1.3"/>
  <text x="44" y="168" text-anchor="end" font-size="8" fill="#334155">100nF (C12)</text>
  <polyline points="54,156 54,140 38,140 38,148" fill="none" stroke="#0f172a" stroke-width="1.3"/>
  <use href="#gnd" x="38" y="148"/>

  <line x1="118" y1="311" x2="86" y2="311" stroke="#b45309" stroke-width="1.5"/>
  <circle cx="86" cy="311" r="2.2" fill="#b45309"/>
  <line x1="86" y1="311" x2="86" y2="302" stroke="#b45309" stroke-width="1.4"/>
  <use href="#v33" x="86" y="302"/>
  <use href="#cap-v" x="86" y="311"/>
  <use href="#gnd" x="86" y="329"/>
  <text x="76" y="324" text-anchor="end" font-size="8" fill="#334155">100nF (C13)</text>

  <polyline points="118,353 86,353 86,364" fill="none" stroke="#0f172a" stroke-width="1.4"/>
  <use href="#gnd" x="86" y="364"/>

  <line x1="258" y1="183" x2="274" y2="183" stroke="#2563eb" stroke-width="1.6"/>
  <use href="#cap-h" x="274" y="183"/>
  <text x="283" y="173" text-anchor="middle" font-size="8" fill="#334155">C7 100nF</text>
  <line x1="292" y1="183" x2="394" y2="183" stroke="#2563eb" stroke-width="1.6"/>

  <line x1="258" y1="223" x2="274" y2="223" stroke="#4f46e5" stroke-width="1.6"/>
  <use href="#cap-h" x="274" y="223"/>
  <text x="283" y="213" text-anchor="middle" font-size="8" fill="#334155">C8 100nF</text>
  <line x1="292" y1="223" x2="322" y2="223" stroke="#4f46e5" stroke-width="1.6"/>
  <circle cx="302" cy="223" r="2.3" fill="#4f46e5"/>
  <polyline points="302,223 302,206 322,206" fill="none" stroke="#4f46e5" stroke-width="1.5"/>
  <text x="325" y="209" font-size="8" font-weight="700" fill="#4f46e5">LO_S11&amp;S21</text>

  <line x1="258" y1="272" x2="274" y2="272" stroke="#4f46e5" stroke-width="1.6"/>
  <use href="#cap-h" x="274" y="272"/>
  <text x="283" y="262" text-anchor="middle" font-size="8" fill="#334155">C9 100nF</text>
  <line x1="292" y1="272" x2="322" y2="272" stroke="#4f46e5" stroke-width="1.6"/>

  <rect x="313" y="215" width="20" height="66" rx="3" fill="#eef2ff" stroke="#4f46e5" stroke-width="1.4"/>
  <circle cx="323" cy="223" r="2.8" fill="#ffffff" stroke="#4f46e5" stroke-width="1.5"/>
  <circle cx="323" cy="248" r="2.8" fill="#4f46e5" stroke="#4f46e5" stroke-width="1.5"/>
  <circle cx="323" cy="272" r="2.8" fill="#ffffff" stroke="#4f46e5" stroke-width="1.5"/>
  <text x="310" y="232" text-anchor="end" font-size="7.5" fill="#475569">1</text>
  <text x="310" y="251" text-anchor="end" font-size="7.5" font-weight="700" fill="#4f46e5">2</text>
  <text x="310" y="275" text-anchor="end" font-size="7.5" fill="#475569">3</text>
  <text x="342" y="226" font-size="8.5" font-weight="700" fill="#312e81">SJ3</text>
  <line x1="326" y1="248" x2="340" y2="248" stroke="#4f46e5" stroke-width="1.6"/>
  <text x="342" y="251" font-size="8.5" font-weight="700" fill="#4f46e5">LO_REF</text>
  <text x="313" y="294" font-size="7.6" fill="#475569">1–2: Shared</text>
  <text x="313" y="303" font-size="7.6" fill="#475569">2–3: Split ≤112.5M</text>

  <line x1="258" y1="315" x2="310" y2="315" stroke="#334155" stroke-width="1.4"/>
  <text x="366" y="318" text-anchor="end" font-size="8.5" font-weight="700" fill="#334155">SCL_GP5</text>

  <line x1="258" y1="345" x2="310" y2="345" stroke="#334155" stroke-width="1.4"/>
  <text x="366" y="348" text-anchor="end" font-size="8.5" font-weight="700" fill="#334155">SDA_GP4</text>

  <circle cx="274" cy="315" r="2" fill="#334155"/>
  <line x1="274" y1="315" x2="274" y2="374" stroke="#334155" stroke-width="1.2"/>
  <use href="#res-v" x="274" y="374"/>
  <text x="267" y="392" text-anchor="end" font-size="8" fill="#334155">4.7k</text>

  <circle cx="298" cy="345" r="2" fill="#334155"/>
  <line x1="298" y1="345" x2="298" y2="374" stroke="#334155" stroke-width="1.2"/>
  <use href="#res-v" x="298" y="374"/>
  <text x="305" y="392" text-anchor="end" font-size="8" fill="#334155">4.7k</text>

  <line x1="274" y1="402" x2="298" y2="402" stroke="#b45309" stroke-width="1.5"/>
  <line x1="286" y1="402" x2="286" y2="414" stroke="#b45309" stroke-width="1.5"/>
  <text x="286" y="428" text-anchor="middle" font-size="8.5" font-weight="700" fill="#b45309">+3.3VA</text>

  <!-- ZONE 2: PADS, SPLITTER, BRIDGE & SMA PORTS -->
  <rect x="384" y="68" width="316" height="556" rx="6" fill="#f8fafc" stroke="#cbd5e1" stroke-width="1"/>
  <text x="396" y="86" font-size="11" font-weight="700" fill="#1e3a8a">2. PADS, 6 dB SPLITTER, BRIDGE &amp; PORTS</text>

  <text x="440" y="158" text-anchor="middle" font-size="9" font-weight="700" fill="#1e40af">5.7 dB Pi Pad</text>
  <circle cx="408" cy="183" r="2.2" fill="#2563eb"/>
  <use href="#res-v" x="408" y="183"/>
  <use href="#gnd" x="408" y="211"/>
  <text x="402" y="201" text-anchor="end" font-size="8" fill="#334155">150Ω</text>

  <line x1="394" y1="183" x2="426" y2="183" stroke="#2563eb" stroke-width="1.6"/>
  <use href="#res-h" x="426" y="183"/>
  <text x="440" y="175" text-anchor="middle" font-size="8" fill="#334155">33Ω</text>
  <line x1="454" y1="183" x2="496" y2="183" stroke="#2563eb" stroke-width="1.6"/>

  <circle cx="472" cy="183" r="2.2" fill="#2563eb"/>
  <use href="#res-v" x="472" y="183"/>
  <use href="#gnd" x="472" y="211"/>
  <text x="479" y="201" font-size="8" fill="#334155">150Ω</text>

  <rect x="486" y="168" width="46" height="30" rx="4" fill="#dbeafe" stroke="#1d4ed8" stroke-width="1.2"/>
  <text x="509" y="181" text-anchor="middle" font-size="7.5" font-weight="700" fill="#1e3a8a">6 dB Δ</text>
  <text x="509" y="191" text-anchor="middle" font-size="7.2" fill="#1e40af">3×51Ω</text>

  <polyline points="509,168 509,148 530,148" fill="none" stroke="#2563eb" stroke-width="1.6"/>
  <text x="574" y="122" text-anchor="middle" font-size="9" font-weight="700" fill="#1e40af">Ref Pad (10.3 dB)</text>

  <circle cx="540" cy="148" r="2.2" fill="#2563eb"/>
  <use href="#res-v" x="540" y="148"/>
  <use href="#gnd" x="540" y="176"/>
  <text x="534" y="166" text-anchor="end" font-size="8" fill="#334155">100Ω</text>

  <line x1="530" y1="148" x2="560" y2="148" stroke="#2563eb" stroke-width="1.6"/>
  <use href="#res-h" x="560" y="148"/>
  <text x="574" y="140" text-anchor="middle" font-size="8" fill="#334155">75Ω</text>
  <line x1="588" y1="148" x2="695" y2="148" stroke="#2563eb" stroke-width="1.6"/>

  <circle cx="608" cy="148" r="2.2" fill="#2563eb"/>
  <use href="#res-v" x="608" y="148"/>
  <use href="#gnd" x="608" y="176"/>
  <text x="615" y="166" font-size="8" fill="#334155">100Ω</text>

  <line x1="496" y1="198" x2="496" y2="250" stroke="#2563eb" stroke-width="1.6"/>
  <circle cx="496" cy="250" r="2.5" fill="#2563eb"/>
  <text x="496" y="242" text-anchor="middle" font-size="9.5" font-weight="700" fill="#1e3a8a">Wheatstone Bridge</text>

  <polyline points="496,250 438,250 438,264" fill="none" stroke="#2563eb" stroke-width="1.5"/>
  <use href="#res-v" x="438" y="264"/>
  <text x="431" y="282" text-anchor="end" font-size="8.5" fill="#334155">51Ω 1%</text>
  <line x1="438" y1="292" x2="438" y2="324" stroke="#2563eb" stroke-width="1.5"/>
  <circle cx="438" cy="310" r="2.5" fill="#2563eb"/>
  <use href="#res-v" x="438" y="324"/>
  <text x="431" y="342" text-anchor="end" font-size="8.5" fill="#334155">51Ω 1%</text>
  <use href="#gnd" x="438" y="352"/>

  <polyline points="496,250 554,250 554,264" fill="none" stroke="#2563eb" stroke-width="1.5"/>
  <use href="#res-v" x="554" y="264"/>
  <text x="561" y="282" text-anchor="start" font-size="8.5" fill="#334155">51Ω 1%</text>
  <line x1="554" y1="292" x2="554" y2="358" stroke="#2563eb" stroke-width="1.5"/>
  <circle cx="554" cy="310" r="2.5" fill="#2563eb"/>

  <line x1="438" y1="310" x2="468" y2="310" stroke="#2563eb" stroke-width="1.4"/>
  <line x1="554" y1="310" x2="516" y2="310" stroke="#2563eb" stroke-width="1.4"/>
  <path d="M 468 310 A 4 4 0 0 1 476 310 A 4 4 0 0 1 484 310 A 4 4 0 0 1 492 310 A 4 4 0 0 1 500 310 A 4 4 0 0 1 508 310 L 516 310" fill="none" stroke="#2563eb" stroke-width="1.5"/>
  <line x1="468" y1="318" x2="516" y2="318" stroke="#0f172a" stroke-width="1.3"/>
  <line x1="468" y1="322" x2="516" y2="322" stroke="#0f172a" stroke-width="1.3"/>
  <path d="M 468 330 A 4 4 0 0 0 476 330 A 4 4 0 0 0 484 330 A 4 4 0 0 0 492 330 A 4 4 0 0 0 500 330 A 4 4 0 0 0 508 330 L 516 330" fill="none" stroke="#2563eb" stroke-width="1.5"/>
  <text x="496" y="298" text-anchor="middle" font-size="8" font-weight="700" fill="#1e3a8a">T_B1 (BN43-2402 2T)</text>

  <polyline points="468,330 468,352" fill="none" stroke="#0f172a" stroke-width="1.4"/>
  <use href="#gnd" x="468" y="352"/>
  <polyline points="516,330 516,338 695,338" fill="none" stroke="#2563eb" stroke-width="1.6"/>

  <use href="#cap-v" x="554" y="358"/>
  <text x="544" y="371" text-anchor="end" font-size="8" fill="#334155">C3 100nF</text>
  <polyline points="554,376 554,402 572,402" fill="none" stroke="#2563eb" stroke-width="1.6"/>

  <rect x="572" y="382" width="106" height="42" rx="5" fill="#fef2f2" stroke="#dc2626" stroke-width="1.8"/>
  <text x="625" y="400" text-anchor="middle" font-size="11" font-weight="700" fill="#991b1b">J1: Port 1</text>
  <text x="625" y="415" text-anchor="middle" font-size="8.5" fill="#7f1d1d">SMA (DUT_S11)</text>

  <polyline points="625,424 625,450 444,450 444,504" fill="none" stroke="#dc2626" stroke-width="1.5" stroke-dasharray="4,3"/>
  <text x="534" y="444" text-anchor="middle" font-size="8.5" font-weight="600" fill="#be123c">External DUT / SOLT Cal</text>

  <rect x="396" y="504" width="96" height="44" rx="5" fill="#fef2f2" stroke="#dc2626" stroke-width="1.8"/>
  <text x="444" y="523" text-anchor="middle" font-size="11" font-weight="700" fill="#991b1b">J2: Port 2</text>
  <text x="444" y="538" text-anchor="middle" font-size="8.5" fill="#7f1d1d">SMA (DUT_S21)</text>

  <line x1="492" y1="528" x2="510" y2="528" stroke="#2563eb" stroke-width="1.6"/>
  <use href="#cap-h" x="510" y="528"/>
  <text x="519" y="518" text-anchor="middle" font-size="8" fill="#334155">C2 100nF</text>
  <line x1="528" y1="528" x2="564" y2="528" stroke="#2563eb" stroke-width="1.6"/>

  <text x="592" y="502" text-anchor="middle" font-size="9" font-weight="700" fill="#1e40af">Thru Pad (7.35 dB)</text>
  <circle cx="554" cy="528" r="2.2" fill="#2563eb"/>
  <use href="#res-v" x="554" y="528"/>
  <use href="#gnd" x="554" y="556"/>
  <text x="548" y="546" text-anchor="end" font-size="8" fill="#334155">120Ω</text>

  <use href="#res-h" x="564" y="528"/>
  <text x="578" y="520" text-anchor="middle" font-size="8" fill="#334155">47Ω</text>
  <line x1="592" y1="528" x2="695" y2="528" stroke="#2563eb" stroke-width="1.6"/>

  <circle cx="620" cy="528" r="2.2" fill="#2563eb"/>
  <use href="#res-v" x="620" y="528"/>
  <use href="#gnd" x="620" y="556"/>
  <text x="627" y="546" font-size="8" fill="#334155">120Ω</text>

  <text x="716" y="375" text-anchor="middle" font-size="7.5" font-weight="700" fill="#4f46e5">LO_S11&amp;S21</text>
  <line x1="709" y1="384" x2="709" y2="574" stroke="#4f46e5" stroke-width="1.6" stroke-dasharray="4,2"/>
  <circle cx="709" cy="384" r="2.5" fill="#4f46e5"/>

  <!-- ZONE 3: 3× MIXER + IF AMP CHANNELS -->
  <g transform="translate(755, 80)">
    <text x="8" y="2" font-size="11" font-weight="700" fill="#0f766e">CH 1 (REF): T4 (BN43-2402, 2T:2+2T) + D5 (BAS70-04) + U12A (MCP6002T #1A)</text>
    <line x1="-60" y1="68" x2="-36" y2="68" stroke="#2563eb" stroke-width="1.6"/>
    <use href="#cap-h" x="-36" y="68"/>
    <text x="-27" y="58" text-anchor="middle" font-size="8" fill="#334155">C5 100nF</text>
    <line x1="-18" y1="68" x2="0" y2="68" stroke="#2563eb" stroke-width="1.6"/>
    <text x="-49" y="117" text-anchor="end" font-size="8.5" font-weight="700" fill="#4f46e5">LO_REF</text>
    <line x1="-46" y1="114" x2="-34" y2="114" stroke="#4f46e5" stroke-width="1.5"/>
    <use href="#res-h" x="-34" y="114"/>
    <text x="-20" y="106" text-anchor="middle" font-size="8" fill="#334155">33Ω</text>
    <line x1="-6" y1="114" x2="10" y2="114" stroke="#4f46e5" stroke-width="1.5"/>
    <use href="#mixer-if-core"/>
    <text x="332" y="64" font-size="7.5" fill="#475569">2</text>
    <text x="332" y="98" font-size="7.5" fill="#475569">3</text>
    <text x="372" y="75" font-size="7.5" fill="#475569">1</text>
    <line x1="458" y1="79" x2="527" y2="79" stroke="#0d9488" stroke-width="1.6"/>
    <text x="492" y="71" text-anchor="middle" font-size="9" font-weight="700" fill="#0f766e">ADC_REF</text>
  </g>

  <g transform="translate(755, 270)">
    <text x="8" y="2" font-size="11" font-weight="700" fill="#0f766e">CH 2 (S₁₁ / REFL): T5 (BN43-2402, 2T:2+2T) + D7 (BAS70-04) + U12B (MCP6002T #1B)</text>
    <line x1="-60" y1="68" x2="-36" y2="68" stroke="#2563eb" stroke-width="1.6"/>
    <use href="#cap-h" x="-36" y="68"/>
    <text x="-27" y="58" text-anchor="middle" font-size="8" fill="#334155">C4 100nF</text>
    <line x1="-18" y1="68" x2="0" y2="68" stroke="#2563eb" stroke-width="1.6"/>
    <line x1="-46" y1="114" x2="-34" y2="114" stroke="#4f46e5" stroke-width="1.5"/>
    <use href="#res-h" x="-34" y="114"/>
    <text x="-20" y="106" text-anchor="middle" font-size="8" fill="#334155">33Ω</text>
    <line x1="-6" y1="114" x2="10" y2="114" stroke="#4f46e5" stroke-width="1.5"/>
    <use href="#mixer-if-core"/>
    <text x="332" y="64" font-size="7.5" fill="#475569">6</text>
    <text x="332" y="98" font-size="7.5" fill="#475569">5</text>
    <text x="372" y="75" font-size="7.5" fill="#475569">7</text>
    <line x1="458" y1="79" x2="527" y2="79" stroke="#0d9488" stroke-width="1.6"/>
    <text x="492" y="71" text-anchor="middle" font-size="9" font-weight="700" fill="#0f766e">ADC_S11</text>
  </g>

  <g transform="translate(755, 460)">
    <text x="8" y="2" font-size="11" font-weight="700" fill="#0f766e">CH 3 (S₂₁ / THRU): T6 (BN43-2402, 2T:2+2T) + D6 (BAS70-04) + U13A (MCP6002T #2A)</text>
    <line x1="-60" y1="68" x2="-36" y2="68" stroke="#2563eb" stroke-width="1.6"/>
    <use href="#cap-h" x="-36" y="68"/>
    <text x="-27" y="58" text-anchor="middle" font-size="8" fill="#334155">C6 100nF</text>
    <line x1="-18" y1="68" x2="0" y2="68" stroke="#2563eb" stroke-width="1.6"/>
    <line x1="-46" y1="114" x2="-34" y2="114" stroke="#4f46e5" stroke-width="1.5"/>
    <use href="#res-h" x="-34" y="114"/>
    <text x="-20" y="106" text-anchor="middle" font-size="8" fill="#334155">33Ω</text>
    <line x1="-6" y1="114" x2="10" y2="114" stroke="#4f46e5" stroke-width="1.5"/>
    <use href="#mixer-if-core"/>
    <text x="332" y="64" font-size="7.5" fill="#475569">2</text>
    <text x="332" y="98" font-size="7.5" fill="#475569">3</text>
    <text x="372" y="75" font-size="7.5" fill="#475569">1</text>
    <line x1="458" y1="79" x2="527" y2="79" stroke="#0d9488" stroke-width="1.6"/>
    <text x="492" y="71" text-anchor="middle" font-size="9" font-weight="700" fill="#0f766e">ADC_S21</text>
  </g>

  <!-- ZONE 4: SOCKETED PICO HEADER -->
  <rect x="1282" y="68" width="216" height="898" rx="8" fill="#f1f5f9" stroke="#334155" stroke-width="2"/>
  <text x="1390" y="94" text-anchor="middle" font-size="13" font-weight="700" fill="#0f172a">A3: Pico / Pico 2 Socket</text>
  <text x="1390" y="110" text-anchor="middle" font-size="9.5" fill="#475569">2× 1×20 Female Header</text>
  <line x1="1296" y1="120" x2="1484" y2="120" stroke="#cbd5e1" stroke-width="1"/>

  <circle cx="1282" cy="159" r="3.2" fill="#0d9488"/>
  <text x="1292" y="163" font-size="10.5" font-weight="600" fill="#0f172a">31   GP26 / ADC0</text>
  <circle cx="1282" cy="349" r="3.2" fill="#0d9488"/>
  <text x="1292" y="353" font-size="10.5" font-weight="600" fill="#0f172a">32   GP27 / ADC1</text>
  <circle cx="1282" cy="539" r="3.2" fill="#0d9488"/>
  <text x="1292" y="543" font-size="10.5" font-weight="600" fill="#0f172a">34   GP28 / ADC2</text>

  <line x1="1260" y1="595" x2="1282" y2="595" stroke="#334155" stroke-width="1.5"/>
  <text x="1256" y="598" text-anchor="end" font-size="8.5" font-weight="700" fill="#334155">SDA_GP4</text>
  <text x="1292" y="599" font-size="10.5" font-weight="600" fill="#334155">6    GP4 / I2C0_SDA</text>

  <line x1="1260" y1="622" x2="1282" y2="622" stroke="#334155" stroke-width="1.5"/>
  <text x="1256" y="625" text-anchor="end" font-size="8.5" font-weight="700" fill="#334155">SCL_GP5</text>
  <text x="1292" y="626" font-size="10.5" font-weight="600" fill="#334155">7    GP5 / I2C0_SCL</text>

  <line x1="1260" y1="662" x2="1282" y2="662" stroke="#d97706" stroke-width="1.6"/>
  <text x="1256" y="665" text-anchor="end" font-size="8.5" font-weight="700" fill="#b45309">VBUS (+5V)</text>
  <text x="1292" y="666" font-size="10.5" font-weight="600" fill="#b45309">40   VBUS (5V Out)</text>

  <circle cx="1282" cy="716" r="3.2" fill="#d97706"/>
  <text x="1292" y="720" font-size="10.5" font-weight="600" fill="#b45309">35   ADC_VREF</text>

  <line x1="1260" y1="754" x2="1282" y2="754" stroke="#0f172a" stroke-width="1.5"/>
  <text x="1256" y="757" text-anchor="end" font-size="8.5" font-weight="700" fill="#0f172a">AGND</text>
  <text x="1292" y="758" font-size="10.5" fill="#0f172a">33   AGND</text>

  <line x1="1260" y1="784" x2="1282" y2="784" stroke="#0f172a" stroke-width="1.5"/>
  <text x="1256" y="787" text-anchor="end" font-size="8.5" font-weight="700" fill="#0f172a">GND</text>
  <text x="1292" y="788" font-size="10.5" fill="#0f172a">38   GND (3, 8, 13..)</text>

  <rect x="1295" y="815" width="190" height="135" rx="6" fill="#ffffff" stroke="#94a3b8" stroke-width="1.2" stroke-dasharray="4,3"/>
  <text x="1390" y="834" text-anchor="middle" font-size="10" font-weight="700" fill="#334155">Inside Pico Board (FYI):</text>
  <text x="1390" y="854" text-anchor="middle" font-size="9" fill="#475569">Pin 36 (3V3) ──[200Ω]── Pin 35</text>
  <text x="1390" y="871" text-anchor="middle" font-size="9" fill="#475569">Pin 35 (VREF) ─[2.2µF]─ AGND</text>
  <line x1="1310" y1="884" x2="1470" y2="884" stroke="#e2e8f0" stroke-width="1"/>
  <text x="1390" y="902" text-anchor="middle" font-size="9" font-weight="600" fill="#1e293b">USB CDC → NanoVNA-Saver</text>
  <text x="1390" y="922" text-anchor="middle" font-size="8.5" fill="#64748b">Firmware sets SMPS PWM mode:</text>
  <text x="1390" y="937" text-anchor="middle" font-size="8.5" fill="#64748b">GPIO23 (Pico) / WL_GPIO1 (W)</text>

  <!-- ZONE 5: BOTTOM POWER, CJ431 & V_BIAS -->
  <rect x="22" y="655" width="1232" height="311" rx="6" fill="#fffbeb" stroke="#d97706" stroke-width="1.4"/>
  <text x="36" y="677" font-size="11" font-weight="700" fill="#92400e">4. ANALOG 3.3V LDO (U14: AMS1117-3.3), PRECISION ADC_VREF (U15: CJ431, 3.00 V), &amp; 1.50 V VIRTUAL GROUND BUFFER</text>

  <rect x="36" y="694" width="350" height="256" rx="5" fill="#ffffff" stroke="#f59e0b" stroke-width="1.2"/>
  <text x="211" y="714" text-anchor="middle" font-size="10.5" font-weight="700" fill="#92400e">Clean Analog Supply (AMS1117-3.3, SOT-223)</text>

  <text x="48" y="756" font-size="9" font-weight="700" fill="#b45309">VBUS (5V)</text>
  <line x1="96" y1="753" x2="148" y2="753" stroke="#d97706" stroke-width="1.8"/>
  <circle cx="114" cy="753" r="2.2" fill="#d97706"/>
  <use href="#cap-v" x="114" y="753"/>
  <use href="#gnd" x="114" y="771"/>
  <text x="106" y="798" text-anchor="middle" font-size="7.5" fill="#334155">C62 10µF</text>
  <circle cx="136" cy="753" r="2.2" fill="#d97706"/>
  <use href="#cap-v" x="136" y="753"/>
  <use href="#gnd" x="136" y="771"/>
  <text x="138" y="809" text-anchor="middle" font-size="7.5" fill="#334155">C23 100nF</text>

  <rect x="148" y="732" width="114" height="58" rx="4" fill="#fef3c7" stroke="#d97706" stroke-width="1.6"/>
  <text x="205" y="748" text-anchor="middle" font-size="10" font-weight="700" fill="#78350f">U14: AMS1117-3.3</text>
  <text x="154" y="762" font-size="8.5" fill="#0f172a">3 VIN</text>
  <text x="256" y="762" text-anchor="end" font-size="8.5" fill="#0f172a">VOUT 2,4</text>
  <text x="205" y="783" text-anchor="middle" font-size="8.5" fill="#0f172a">1 GND</text>
  <line x1="205" y1="790" x2="205" y2="800" stroke="#0f172a" stroke-width="1.4"/>
  <use href="#gnd" x="205" y="800"/>

  <line x1="262" y1="753" x2="348" y2="753" stroke="#d97706" stroke-width="1.8"/>
  <circle cx="284" cy="753" r="2.2" fill="#d97706"/>
  <use href="#res-v" x="284" y="753"/>
  <text x="276" y="770" text-anchor="end" font-size="7.5" fill="#334155">R69 1Ω</text>
  <use href="#cap-v" x="284" y="781"/>
  <use href="#gnd" x="284" y="799"/>
  <text x="284" y="821" text-anchor="middle" font-size="7.5" font-weight="600" fill="#92400e">C63 22µF</text>

  <circle cx="322" cy="753" r="2.2" fill="#d97706"/>
  <use href="#cap-v" x="322" y="753"/>
  <use href="#gnd" x="322" y="771"/>
  <text x="322" y="798" text-anchor="middle" font-size="7.5" fill="#334155">C17 100nF</text>

  <use href="#v33" x="348" y="753"/>

  <line x1="48" y1="836" x2="374" y2="836" stroke="#fde68a" stroke-width="1"/>
  <text x="211" y="854" text-anchor="middle" font-size="9" font-weight="600" fill="#78350f">Stability Note (AMS1117 ESR Rule):</text>
  <text x="211" y="870" text-anchor="middle" font-size="8.5" fill="#475569">R69 (1 Ω) in series with C63 (22 µF MLCC) provides</text>
  <text x="211" y="885" text-anchor="middle" font-size="8.5" fill="#475569">the output ESR needed to prevent oscillation.</text>
  <text x="211" y="909" text-anchor="middle" font-size="9" font-weight="600" fill="#334155">Op-Amp Rails (U12 &amp; U13 MCP6002T):</text>
  <text x="211" y="925" text-anchor="middle" font-size="8.5" fill="#475569">Pin 8 → +3.3VA (C18, C19 = 100nF 0402)  •  Pin 4 → GND</text>

  <rect x="402" y="694" width="400" height="256" rx="5" fill="#ffffff" stroke="#f59e0b" stroke-width="1.2"/>
  <text x="602" y="714" text-anchor="middle" font-size="10.5" font-weight="700" fill="#92400e">Precision 3.00 V Reference (U15: CJ431 + R12 0Ω)</text>

  <line x1="430" y1="746" x2="462" y2="746" stroke="#b45309" stroke-width="1.6"/>
  <text x="427" y="736" text-anchor="middle" font-size="7.5" font-weight="700" fill="#b45309">+3.3VA</text>
  <use href="#res-h" x="462" y="746"/>
  <text x="476" y="736" text-anchor="middle" font-size="8" font-weight="700" fill="#0f172a">R1 100Ω</text>
  <line x1="490" y1="746" x2="664" y2="746" stroke="#d97706" stroke-width="1.8"/>
  <circle cx="552" cy="746" r="2.5" fill="#d97706"/>
  <use href="#res-h" x="664" y="746"/>
  <text x="678" y="736" text-anchor="middle" font-size="8" font-weight="700" fill="#0f172a">R12 0Ω</text>
  <line x1="692" y1="746" x2="802" y2="746" stroke="#d97706" stroke-width="1.8"/>

  <circle cx="628" cy="746" r="2.2" fill="#d97706"/>
  <use href="#cap-v" x="628" y="746"/>
  <use href="#gnd" x="628" y="764"/>
  <text x="628" y="791" text-anchor="middle" font-size="7.8" fill="#334155">C68 22µF</text>

  <rect x="496" y="772" width="112" height="82" rx="4" fill="#fef3c7" stroke="#d97706" stroke-width="1.6"/>
  <text x="552" y="785" text-anchor="middle" font-size="8.5" font-weight="600" fill="#0f172a">2  CAT</text>
  <text x="552" y="808" text-anchor="middle" font-size="11" font-weight="700" fill="#78350f">U15: CJ431</text>
  <text x="552" y="823" text-anchor="middle" font-size="8.5" fill="#78350f">(3.00 V Set)</text>
  <text x="502" y="838" font-size="8.5" font-weight="600" fill="#0f172a">1 REF</text>
  <text x="552" y="848" text-anchor="middle" font-size="8.5" font-weight="600" fill="#0f172a">3  AN</text>

  <line x1="552" y1="772" x2="552" y2="746" stroke="#d97706" stroke-width="1.6"/>
  <polyline points="496,834 456,834" fill="none" stroke="#d97706" stroke-width="1.4"/>
  <use href="#res-v" x="456" y="788"/>
  <text x="448" y="806" text-anchor="end" font-size="7.8" fill="#334155">R2 2kΩ</text>
  <line x1="456" y1="788" x2="456" y2="746" stroke="#d97706" stroke-width="1.4"/>
  <line x1="456" y1="816" x2="456" y2="834" stroke="#d97706" stroke-width="1.4"/>
  <circle cx="456" cy="834" r="2.2" fill="#d97706"/>
  <use href="#res-v" x="456" y="834"/>
  <text x="448" y="852" text-anchor="end" font-size="7.8" fill="#334155">R73 10kΩ</text>
  <use href="#gnd" x="456" y="862"/>

  <line x1="552" y1="854" x2="552" y2="868" stroke="#0f172a" stroke-width="1.5"/>
  <use href="#gnd" x="552" y="868"/>
  <text x="552" y="896" text-anchor="middle" font-size="8.5" font-weight="700" fill="#0f172a">GND / AGND (Pin 33)</text>

  <text x="602" y="918" text-anchor="middle" font-size="8.5" fill="#475569">2.50 V × (1 + 2k/10k) = 3.00 V  •  R12 (0 Ω) allows bring-up isolation</text>
  <text x="602" y="934" text-anchor="middle" font-size="8.5" fill="#475569">Verify CJ431 (C3113) SOT-23 pinout: 1=REF, 2=CAT, 3=AN</text>

  <rect x="818" y="694" width="420" height="256" rx="5" fill="#ffffff" stroke="#f59e0b" stroke-width="1.2"/>
  <text x="1028" y="714" text-anchor="middle" font-size="10.5" font-weight="700" fill="#92400e">1.50 V Virtual Ground Buffer (U13B: MCP6002T #2B)</text>

  <polyline points="1282,716 1266,716 1266,746 802,746" fill="none" stroke="#d97706" stroke-width="1.8"/>
  <line x1="802" y1="746" x2="884" y2="746" stroke="#d97706" stroke-width="1.8"/>
  <circle cx="802" cy="746" r="2.5" fill="#d97706"/>
  <text x="867" y="736" text-anchor="middle" font-size="8.5" font-weight="700" fill="#b45309">ADC_VREF (3.00 V)</text>

  <use href="#res-v" x="884" y="746"/>
  <text x="876" y="764" text-anchor="end" font-size="8.5" fill="#334155">R71 10kΩ</text>
  <line x1="884" y1="774" x2="884" y2="806" stroke="#d97706" stroke-width="1.5"/>
  <circle cx="884" cy="790" r="2.5" fill="#d97706"/>
  <use href="#res-v" x="884" y="806"/>
  <text x="876" y="824" text-anchor="end" font-size="8.5" fill="#334155">R72 10kΩ</text>
  <use href="#gnd" x="884" y="834"/>

  <line x1="884" y1="790" x2="930" y2="790" stroke="#d97706" stroke-width="1.5"/>
  <circle cx="930" cy="790" r="2.2" fill="#d97706"/>
  <use href="#cap-v" x="930" y="790"/>
  <use href="#gnd" x="930" y="808"/>
  <text x="940" y="804" font-size="8.5" fill="#334155">C65 1µF</text>

  <line x1="930" y1="790" x2="990" y2="790" stroke="#d97706" stroke-width="1.5"/>
  <polygon points="990,774 990,834 1046,804" fill="#ecfdf5" stroke="#059669" stroke-width="1.7"/>
  <text x="996" y="794" font-size="11" font-weight="700" fill="#065f46">+</text>
  <text x="996" y="822" font-size="11" font-weight="700" fill="#065f46">−</text>
  <text x="996" y="785" font-size="7.5" fill="#475569">5</text>
  <text x="996" y="830" font-size="7.5" fill="#475569">6</text>
  <text x="1036" y="800" font-size="7.5" fill="#475569">7</text>

  <polyline points="1046,804 1062,804 1062,852 974,852 974,818 990,818" fill="none" stroke="#0f172a" stroke-width="1.3"/>
  <circle cx="1062" cy="804" r="2.2" fill="#d97706"/>
  <line x1="1062" y1="804" x2="1118" y2="804" stroke="#d97706" stroke-width="1.8"/>
  <circle cx="1118" cy="804" r="3.2" fill="#d97706"/>
  <text x="1126" y="801" font-size="10" font-weight="700" fill="#b45309">V_BIAS</text>
  <text x="1126" y="815" font-size="8.5" fill="#78350f">(1.50 V)</text>

  <text x="1028" y="902" text-anchor="middle" font-size="8.8" fill="#475569">Feeds non-inverting (+) pins of U12A, U12B, and U13A</text>
  <text x="1028" y="918" text-anchor="middle" font-size="8.8" fill="#475569">(Tracks ADC_VREF midpoint automatically)</text>
</svg>
```

### `vna_firmware_dsp.svg`

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1140 700" width="1140" height="700" font-family="Inter, Segoe UI, Arial, sans-serif">
  <defs>
    <marker id="arr-adc" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#0d9488"/>
    </marker>
    <marker id="arr-dsp" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#2563eb"/>
    </marker>
    <marker id="arr-ctl" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#475569"/>
    </marker>
    <marker id="arr-usb" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#7c3aed"/>
    </marker>
  </defs>

  <rect width="1140" height="700" fill="#f8fafc" rx="8"/>

  <text x="570" y="30" text-anchor="middle" font-size="19" font-weight="700" fill="#0f172a">
    Pico VNA Firmware &amp; Single-Pass Meshed Mixer-FIR Architecture
  </text>
  <text x="570" y="50" text-anchor="middle" font-size="12" fill="#475569">
    Zero-FPU Integer DSP on RP2040 / RP2350  •  SJ3 Shared / Split LO Mode  •  NanoVNA-Saver Protocol
  </text>

  <rect x="25" y="75" width="230" height="230" rx="9" fill="#f0fdfa" stroke="#0d9488" stroke-width="2"/>
  <text x="140" y="96" text-anchor="middle" font-size="13" font-weight="700" fill="#115e59">ADC &amp; DMA Peripherals</text>

  <rect x="40" y="108" width="200" height="70" rx="6" fill="#ffffff" stroke="#14b8a6" stroke-width="1.4"/>
  <text x="140" y="126" text-anchor="middle" font-size="11.5" font-weight="600" fill="#0f766e">3-Ch Round-Robin SAR ADC</text>
  <text x="140" y="142" text-anchor="middle" font-size="10" fill="#334155">ADC0: REF • ADC1: S11 • ADC2: S21</text>
  <text x="140" y="157" text-anchor="middle" font-size="10" fill="#334155">480 kSPS total (DIV = 99 @ 48 MHz)</text>
  <text x="140" y="171" text-anchor="middle" font-size="10" font-weight="600" fill="#0f766e">= 160.0 kSPS per channel</text>

  <line x1="140" y1="178" x2="140" y2="198" stroke="#0d9488" stroke-width="2" marker-end="url(#arr-adc)"/>

  <rect x="40" y="201" width="200" height="92" rx="6" fill="#ffffff" stroke="#14b8a6" stroke-width="1.4"/>
  <text x="140" y="219" text-anchor="middle" font-size="11.5" font-weight="600" fill="#0f766e">DMA Ping-Pong Buffers</text>
  <text x="140" y="235" text-anchor="middle" font-size="10" fill="#334155">Buffer A / B: 480 samples (1 ms)</text>
  <text x="140" y="250" text-anchor="middle" font-size="10" fill="#334155">Zero CPU IRQ per sample</text>
  <text x="140" y="265" text-anchor="middle" font-size="10" fill="#334155">IRQ fires once / ms to wake Core 1</text>
  <text x="140" y="282" text-anchor="middle" font-size="9.5" fill="#64748b">(Drops initial 1.5 ms settle data)</text>

  <rect x="25" y="320" width="230" height="218" rx="9" fill="#eff6ff" stroke="#2563eb" stroke-width="2"/>
  <text x="140" y="341" text-anchor="middle" font-size="13" font-weight="700" fill="#1e3a8a">I2C0 Synthesizer Driver</text>
  <text x="140" y="359" text-anchor="middle" font-size="10" font-weight="600" fill="#1d4ed8">Odd-Harmonic Planner (n = 1, 3, 5)</text>
  <text x="140" y="375" text-anchor="middle" font-size="9.5" fill="#334155">≤200M (n=1) • 200–600M (n=3) • &gt;600M (n=5)</text>
  <text x="140" y="390" text-anchor="middle" font-size="9.5" fill="#334155">PLLA → CLK0 = f / n   |   PLLB → Δf = f_IF / n</text>

  <rect x="35" y="400" width="210" height="92" rx="5" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2"/>
  <text x="140" y="416" text-anchor="middle" font-size="10" font-weight="700" fill="#1e3a8a">LO Config (Matches Jumper SJ3)</text>
  <text x="42" y="432" font-size="9.3" fill="#334155">• SJ3 1–2 (Shared): CLK1 → all 3, CLK2 off</text>
  <text x="42" y="446" font-size="9" fill="#64748b">  (Mandatory &gt;112.5 MHz; works to 5 kHz)</text>
  <text x="42" y="462" font-size="9.3" fill="#1d4ed8">• SJ3 2–3 (Split): CLK2 → Ref, CLK1 → 2 &amp; 3</text>
  <text x="42" y="476" font-size="9" fill="#1e40af">  (MS1=MS2 even int + PLLB reset Reg 177;</text>
  <text x="42" y="487" font-size="9" fill="#1e40af">   300 kHz – 112.5 MHz fundamental only)</text>

  <text x="140" y="509" text-anchor="middle" font-size="9.8" font-weight="600" fill="#1e40af">Wait 1.5 ms (PLL + 22 kHz LPF settle)</text>
  <text x="140" y="525" text-anchor="middle" font-size="9.5" fill="#64748b">I2C0 @ 400 kHz → Y3 MS5351M (0x60)</text>

  <rect x="25" y="552" width="230" height="78" rx="9" fill="#fffbeb" stroke="#d97706" stroke-width="1.8"/>
  <text x="140" y="572" text-anchor="middle" font-size="12" font-weight="700" fill="#92400e">Board Init &amp; Noise Guard</text>
  <text x="140" y="590" text-anchor="middle" font-size="10" fill="#78350f">• Force SMPS PWM mode:</text>
  <text x="140" y="605" text-anchor="middle" font-size="10" fill="#78350f">GPIO23 = 1 (Pico) / WL_GPIO1 (Pico W)</text>
  <text x="140" y="620" text-anchor="middle" font-size="9.5" fill="#92400e">Eliminates audio-band PFM ripple</text>

  <rect x="285" y="75" width="575" height="350" rx="10" fill="#ffffff" stroke="#2563eb" stroke-width="2.2"/>
  <text x="572" y="99" text-anchor="middle" font-size="13.5" font-weight="700" fill="#1e3a8a">
    Core 1: Single-Pass Meshed Mixer-FIR (3 Channels in Parallel)
  </text>

  <line x1="240" y1="247" x2="299" y2="172" stroke="#0d9488" stroke-width="2.2" marker-end="url(#arr-adc)"/>

  <rect x="302" y="118" width="128" height="108" rx="7" fill="#f0fdfa" stroke="#0d9488" stroke-width="1.6"/>
  <text x="366" y="138" text-anchor="middle" font-size="11.5" font-weight="700" fill="#115e59">1. De-Interleave</text>
  <text x="366" y="156" text-anchor="middle" font-size="10" fill="#334155">Subtract DC (2048)</text>
  <text x="366" y="172" text-anchor="middle" font-size="10" fill="#334155">x₀[n] → ADC0 (REF)</text>
  <text x="366" y="187" text-anchor="middle" font-size="10" fill="#334155">x₁[n] → ADC1 (S11)</text>
  <text x="366" y="202" text-anchor="middle" font-size="10" fill="#334155">x₂[n] → ADC2 (S21)</text>
  <text x="366" y="218" text-anchor="middle" font-size="9.5" font-weight="600" fill="#0f766e">160 kSPS / ch</text>

  <line x1="430" y1="172" x2="452" y2="172" stroke="#2563eb" stroke-width="2" marker-end="url(#arr-dsp)"/>

  <rect x="455" y="118" width="190" height="108" rx="7" fill="#eff6ff" stroke="#2563eb" stroke-width="1.6"/>
  <text x="550" y="138" text-anchor="middle" font-size="11.5" font-weight="700" fill="#1e3a8a">2. Pre-Multiplied LUT</text>
  <text x="550" y="156" text-anchor="middle" font-size="10" fill="#334155">Exact 16-pt Q15 NCO (10 kHz)</text>
  <text x="550" y="172" text-anchor="middle" font-size="10" fill="#334155">× Hann Window w[n] (or Rect)</text>
  <text x="550" y="188" text-anchor="middle" font-size="10" fill="#334155">C[n], S[n] in int16_t</text>
  <text x="550" y="203" text-anchor="middle" font-size="9.5" fill="#475569">M = 5,120 (32 ms, 20.5 KB RAM)</text>
  <text x="550" y="218" text-anchor="middle" font-size="9.5" font-weight="600" fill="#1d4ed8">Zero phase truncation spurs</text>

  <line x1="645" y1="172" x2="667" y2="172" stroke="#2563eb" stroke-width="2" marker-end="url(#arr-dsp)"/>

  <rect x="670" y="118" width="174" height="108" rx="7" fill="#eff6ff" stroke="#2563eb" stroke-width="1.6"/>
  <text x="757" y="138" text-anchor="middle" font-size="11.5" font-weight="700" fill="#1e3a8a">3. Integer MAC (int64)</text>
  <text x="757" y="156" text-anchor="middle" font-size="10" fill="#334155">I_c = Σ x_c[n] · C[n]</text>
  <text x="757" y="172" text-anchor="middle" font-size="10" fill="#334155">Q_c = Σ x_c[n] · S[n]</text>
  <text x="757" y="188" text-anchor="middle" font-size="10" fill="#334155">No CIC comb droop!</text>
  <text x="757" y="203" text-anchor="middle" font-size="9.5" fill="#475569">IFBW ≈ 30–60 Hz</text>
  <text x="757" y="218" text-anchor="middle" font-size="9.5" font-weight="600" fill="#1d4ed8">&lt;10% of 1 M0+ core</text>

  <line x1="757" y1="226" x2="757" y2="249" stroke="#2563eb" stroke-width="2" marker-end="url(#arr-dsp)"/>
  <rect x="302" y="252" width="542" height="76" rx="7" fill="#eef2ff" stroke="#4f46e5" stroke-width="1.6"/>
  <text x="573" y="273" text-anchor="middle" font-size="12" font-weight="700" fill="#312e81">
    4. Final Phasors &amp; Complex Ratio (Once Per Frequency Point — Soft-Float OK!)
  </text>
  <text x="573" y="294" text-anchor="middle" font-size="11" fill="#1e293b">
    Outputs:  V_ref = I₀ + jQ₀ ,   V_S11 = I₁ + jQ₁ ,   V_S21 = I₂ + jQ₂   (int64_t → float)
  </text>
  <text x="573" y="314" text-anchor="middle" font-size="11" font-weight="600" fill="#3730a3">
    S₁₁ = V_S11 / V_ref    •    S₂₁ = V_S21 / V_ref    (Cancels MS5351M phase &amp; ADC mux skew)
  </text>

  <rect x="302" y="340" width="542" height="68" rx="6" fill="#f8fafc" stroke="#94a3b8" stroke-width="1.2" stroke-dasharray="4,3"/>
  <text x="573" y="359" text-anchor="middle" font-size="11" font-weight="700" fill="#334155">
    5th-Harmonic Orthogonality Rule (600–900 MHz)
  </text>
  <text x="573" y="377" text-anchor="middle" font-size="10" fill="#475569">
    Use exact integer multiples of 0.5 ms (2 kHz fundamental beat) with a rectangular window
  </text>
  <text x="573" y="393" text-anchor="middle" font-size="10" fill="#475569">
    so 1× (2 kHz) and 3× (6 kHz) sit on exact DFT nulls — or run f_IF(5×) = 2–3 kHz.
  </text>

  <rect x="285" y="450" width="575" height="180" rx="10" fill="#ffffff" stroke="#334155" stroke-width="2.2"/>
  <text x="572" y="473" text-anchor="middle" font-size="13.5" font-weight="700" fill="#0f172a">
    Core 0: Sweep State Machine &amp; NanoVNA-Saver Protocol
  </text>

  <rect x="302" y="486" width="286" height="128" rx="7" fill="#f1f5f9" stroke="#64748b" stroke-width="1.4"/>
  <text x="445" y="505" text-anchor="middle" font-size="11.5" font-weight="700" fill="#1e293b">Sweep Sequencer (101-pt Segments)</text>
  <text x="314" y="524" font-size="10" fill="#334155">1. Parse scan &lt;f_start&gt; &lt;f_stop&gt; 101</text>
  <text x="314" y="541" font-size="10" fill="#334155">2. For k = 0..100: Set MS5351M → Wait 1.5 ms</text>
  <text x="314" y="558" font-size="10" fill="#334155">3. Trigger DMA + Core 1 → Save S₁₁[k], S₂₁[k]</text>
  <text x="314" y="575" font-size="10" fill="#334155">4. Emit "ch&gt;" prompt (~1.8–3.5 s / segment)</text>
  <text x="445" y="598" text-anchor="middle" font-size="9.5" font-weight="600" fill="#0f766e">Safe under NanoVNA-Saver serial timeout!</text>

  <rect x="604" y="486" width="240" height="128" rx="7" fill="#f1f5f9" stroke="#64748b" stroke-width="1.4"/>
  <text x="724" y="505" text-anchor="middle" font-size="11.5" font-weight="700" fill="#1e293b">ASCII Command Parser</text>
  <text x="614" y="524" font-size="9.8" fill="#334155">• info / version  (board &amp; features)</text>
  <text x="614" y="540" font-size="9.8" fill="#334155">• frequencies     (101 freq list in Hz)</text>
  <text x="614" y="556" font-size="9.8" fill="#334155">• data 0 / data 1 (S₁₁ / S₂₁ Re Im pairs)</text>
  <text x="614" y="572" font-size="9.8" font-weight="600" fill="#1d4ed8">• bandwidth &lt;hz&gt; (sets FIR taps M)</text>
  <text x="614" y="588" font-size="9.8" font-weight="600" fill="#4f46e5">• lomode &lt;shared|split&gt; (SJ3 mode)</text>
  <text x="614" y="604" font-size="9" fill="#64748b">  (Bench-test CLK1 vs CLK1+CLK2)</text>

  <line x1="445" y1="450" x2="445" y2="428" stroke="#475569" stroke-width="2" marker-end="url(#arr-ctl)" marker-start="url(#arr-ctl)"/>
  <text x="453" y="443" font-size="9.5" font-weight="600" fill="#475569">FIFO / Spinlock (Trigger &amp; S₁₁/S₂₁)</text>

  <polyline points="285,520 270,520 270,430 258,430" fill="none" stroke="#475569" stroke-width="2" marker-end="url(#arr-ctl)"/>

  <rect x="885" y="450" width="230" height="180" rx="10" fill="#f5f3ff" stroke="#7c3aed" stroke-width="2"/>
  <text x="1000" y="476" text-anchor="middle" font-size="13" font-weight="700" fill="#5b21b6">Host Transport Layer</text>

  <rect x="900" y="492" width="200" height="54" rx="6" fill="#ffffff" stroke="#a78bfa" stroke-width="1.4"/>
  <text x="1000" y="514" text-anchor="middle" font-size="11" font-weight="600" fill="#4c1d95">TinyUSB CDC Serial</text>
  <text x="1000" y="531" text-anchor="middle" font-size="10" fill="#475569">Pico / Pico 2 USB-COM Port</text>

  <rect x="900" y="560" width="200" height="54" rx="6" fill="#ffffff" stroke="#a78bfa" stroke-width="1.4" stroke-dasharray="4,3"/>
  <text x="1000" y="582" text-anchor="middle" font-size="11" font-weight="600" fill="#6d28d9">Optional: Pico 2 W Wi-Fi</text>
  <text x="1000" y="598" text-anchor="middle" font-size="9.5" fill="#475569">TCP Socket ↔ PC Virtual COM</text>

  <line x1="860" y1="535" x2="882" y2="535" stroke="#7c3aed" stroke-width="2.2" marker-end="url(#arr-usb)" marker-start="url(#arr-usb)"/>

  <rect x="885" y="75" width="230" height="350" rx="10" fill="#f1f5f9" stroke="#334155" stroke-width="2.2"/>
  <text x="1000" y="102" text-anchor="middle" font-size="14" font-weight="700" fill="#0f172a">PC: NanoVNA-Saver</text>
  <text x="1000" y="120" text-anchor="middle" font-size="10.5" fill="#475569">Offloads UI &amp; Calibration Math</text>

  <rect x="900" y="138" width="200" height="72" rx="6" fill="#ffffff" stroke="#94a3b8" stroke-width="1.3"/>
  <text x="1000" y="158" text-anchor="middle" font-size="11" font-weight="600" fill="#1e293b">Multi-Segment &amp; Averaging</text>
  <text x="1000" y="175" text-anchor="middle" font-size="10" fill="#475569">500 pts = 5 × 101-pt segments</text>
  <text x="1000" y="191" text-anchor="middle" font-size="10" fill="#475569">Optional 3×–10× averaging</text>
  <text x="1000" y="204" text-anchor="middle" font-size="9.5" fill="#64748b">(5–45 s total sweep time)</text>

  <rect x="900" y="224" width="200" height="184" rx="6" fill="#ffffff" stroke="#94a3b8" stroke-width="1.3"/>
  <text x="1000" y="245" text-anchor="middle" font-size="11" font-weight="600" fill="#1e293b">SOLT Calibration &amp; Plots</text>
  <text x="914" y="266" font-size="10.5" fill="#334155">• 12-Term / SOLT Error Removal</text>
  <text x="914" y="286" font-size="10.5" fill="#334155">• Smith Chart (Z, Γ, VSWR)</text>
  <text x="914" y="306" font-size="10.5" fill="#334155">• S₁₁ Return Loss &amp; Phase</text>
  <text x="914" y="326" font-size="10.5" fill="#334155">• S₂₁ Filter Magnitude &amp; Delay</text>
  <text x="914" y="348" font-size="10.5" font-weight="700" fill="#0f172a">• TDR (IFFT)</text>
  <text x="922" y="365" font-size="9.5" fill="#475569">Coax length, velocity factor,</text>
  <text x="922" y="379" font-size="9.5" fill="#475569">and impedance discontinuities</text>

  <line x1="1000" y1="447" x2="1000" y2="428" stroke="#7c3aed" stroke-width="2.4" marker-end="url(#arr-usb)" marker-start="url(#arr-usb)"/>

  <text x="570" y="666" text-anchor="middle" font-size="11" fill="#475569">
    Bench A/B Test: Measure S₂₁ floor &amp; S₁₁ phase continuity across 112.5 MHz &amp; 300 kHz with SJ3 in both positions
  </text>
</svg>
```