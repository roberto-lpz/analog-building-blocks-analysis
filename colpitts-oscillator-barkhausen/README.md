# 10 MHz BJT Colpitts Oscillator — Barkhausen Derivation & LTspice Validation

Symbolic third-order loop-gain derivation in **wxMaxima** using the **Barkhausen criterion**, translated to standard **E24** components with split emitter degeneration and validated in **LTspice 26** (`2N2222`, `Rser = 1 Ω`).
Open-loop `.ac` result: **+4.31 dB (`1.642×`) at 9.928 MHz (`0.00°`)**; steady-state `.tran` oscillation: **9.823 MHz** (`-1.45%` vs. E24 ideal, `4.55 Vpp` at collector). **Status:** `Simulation Documented` (asset uploads, `.four` THD, and full PDF report pending).

<!-- Pending upload: uncomment once hero plot is added
![LTspice steady-state waveform](simulation/plots/hero-transient-steady.png)
-->
*Hero plot pending upload:* `simulation/plots/hero-transient-steady.png`

---

## 1. Key Results: Target vs. Hand Calculation vs. LTspice

| Parameter | Ideal Target | E24 Hand Calc | LTspice (`2N2222`, `Rser = 1 Ω`) | Error / Notes |
| --- | ---: | ---: | ---: | --- |
| `ICQ` | `3.00 mA` | `3.10 mA` | `3.12 mA` | `+0.6%` vs. E24 (`.op`) |
| `VCEQ` | `5.00 V` | `4.83 V` | `4.78 V` | `-1.0%` vs. E24 (`.op`) |
| `VBEQ` | `0.70 V` (assumed) | `0.70 V` | `0.685 V` | `-2.2%` (`.op`) |
| `βDC` | `100–300` (design range) | — | `206.1` | LTspice `.op` (`2N2222` model) |
| Unloaded `Av` (exact) | `4.00` | `3.84` | `3.825` (`re = 8.30 Ω`) | `-0.4%` vs. E24 |
| Open-loop `f_0deg` (`.ac`) | `10.00 MHz` | `9.967 MHz` | `9.928 MHz` (`9,928,203.74 Hz`, `0.00°`) | `-0.39%` vs. E24 (`+1.98 pF` equiv. `Ceq`) |
| Startup loop gain `\|T(jω0)\|` | `4.00` (lossless) | `1.643×` (`+4.31 dB`, incl. `Rser`) | `1.642×` (`+4.31 dB`) | Matches analytical within `0.01 dB` (open-loop, unloaded) |
| Steady-state `f_osc` (`.tran`) | `10.00 MHz` | `9.967 MHz` | `9.823 MHz` (`9.8226164 MHz`, `T = 101.81 ns`) | `-1.45%` vs. E24 (`-1.06%` vs. `.ac`, `+7.53 pF` equiv. `Ceq`) |
| `Vc_max` | — | — | `9.92 V` | `.tran` (`2N2222`, `Rser = 1 Ω`) |
| `Vc_min` | — | — | `5.37 V` (`5.368 V`) | `.tran` (`MIN(V(vc))`; `4.55 Vpp` swing, `7.64 V` midpoint, no hard saturation) |
| `Vx` swing / DC offset | — | — | `3.17–7.68 V` (`4.51 Vpp`, `+5.42 V` DC) | Caused by `uic` capacitive-divider charging of floating tank island |
| THD | — | — | `[TODO: run .four]` | Pending `.four 9.822616Meg 10 20 V(vc)` |
| Total DC power | — | — | `40.67 mW` (`PQ1 ≈ 14.9 mW`) | LTspice `.op` |

---

## 2. Barkhausen Criterion Analysis

### 2.1 Overview & Design Goals
- **Supply / Q-point target:** `VCC = 12 V`, centered collector swing with `ICQ ≈ 3.00 mA` and `VCEQ ≈ 5.00 V` (stiff voltage divider limits `IC` drift across `β = 100–300`).
- **E24 rounding (calculated):** `ICQ = 3.10 mA`, `VCEQ = 4.83 V`, unloaded `Av = 3.84`.
- **Operating headroom check (`.op`/`.tran`):** With `VCC = 12 V`, `ICQ = 3.12 mA`, `RC = 1.3 kΩ`, and `βDC = 206.1`, the DC node voltages sit at `VCQ ≈ 7.94 V` and `VEQ ≈ 3.17 V`, leaving `~2.20 V` above emitter voltage at `Vc_min = 5.37 V`.
- **Split emitter degeneration rationale:** `RE = RE1 + RE2`, with only `RE1` AC-bypassed by `CE`, sets a controlled small-signal gain (`Av ≈ 3.8`) instead of fully bypassing `RE` (which would cause excessive gain and hard clipping), while preserving startup margin against inductor loss (`Rser = 1 Ω`, `QL ≈ 63`).

### 2.2 Symbolic Derivation (Lossless Prototype & Loss Note)
Neglecting `ro` and assuming an unloaded base at the oscillation frequency (`R1 || R2 || Rin,b ≈ 8.7 kΩ >> X_C2 = 31.2 Ω` at 10 MHz):

$$g_m' = \frac{\beta}{h_{ie} + (\beta + 1)R_{E2}} \approx \frac{1}{r_e + R_{E2}}, \qquad A_v = g_m' R_C$$

$$T(s) = \frac{v_x}{v_i}(s) = \frac{-A_v}{C_1 C_2 L R_C s^3 + C_2 L s^2 + (C_1 + C_2)R_C s + 1}$$

For $s = j\omega$, enforcing $\operatorname{Im}\{D(j\omega_0)\} = 0$ with $\operatorname{Re}\{D(j\omega_0)\} < 0$ yields:

$$\omega_0 = \frac{1}{\sqrt{L C_{eq}}}, \qquad C_{eq} = \frac{C_1 C_2}{C_1 + C_2}, \qquad A_{v,\min} = \frac{C_2}{C_1}$$

With `C1 = C2 = 510 pF` (`Ceq = 255.0 pF`) and `L1 = 1 µH`, the ideal/E24 resonant frequency is $f_0 = 9.967\ \mathrm{MHz}$. Including `Rser = 1 Ω` in the damped tank model with the `.op` transconductance (`Av = 3.825`) yields an unloaded analytical loop gain of `|T(jω0)| = 1.643×` (`+4.31 dB`), matching LTspice `.ac` within `0.01 dB`. *(Damped closed-form equation with `Rser`: `[TODO: paste damped T(s) expression from colpitts-barkhausen.wxmx]`.)*

### 2.3 Component Selection Rationale

| Item | Selected Value | Rationale |
| --- | --- | --- |
| `VCC` | `12 V` | Headroom for a centered collector swing around `VCEQ ≈ 5 V` |
| `L1 / Rser` | `1 µH`, `Rser = 1 Ω` (`QL ≈ 63`) | Sets ~10 MHz tank inductance with realistic copper loss |
| `C1 / C2` | `510 pF / 510 pF` (`Ceq = 255.0 pF`) | Nearest E24 to `506.6 pF`; equal tap (`Av,min = C2/C1 = 1` ideal) |
| `RC` | `1.3 kΩ` | Sets collector bias and small-signal gain with `RE2` |
| `RE1 / RE2` | `RE1 = 680 Ω` (bypassed), `RE2 = 330 Ω` (unbypassed) | Split degeneration: `RE2` stabilizes gain/linearity; `RE1` adds DC emitter resistance for bias stability |
| `R1 / R2` | `30 kΩ / 15 kΩ` | Stiff base divider for `VCC = 12 V` bias target |
| `CO / CB / CE` | `10 nF / 10 nF / 10 nF` | Output coupling (`CO`), feedback coupling (`CB`), and `RE1` AC bypass (`CE`) |
| `Q1` | `2N2222` | General-purpose NPN for LTspice validation |

### 2.4 Why Simulation Differs From Ideal Math
- **Two-stage frequency shift (`9.967 → 9.928 → 9.823 MHz`):** `Rser = 1 Ω` alone moves `f0` by only `~+0.02%`. Linearized `2N2222` junction capacitances account for the `.ac` shift to `9.928 MHz` (`+1.98 pF` equiv. `Ceq`), while voltage-dependent `Cbc`/Miller capacitance over large-signal swing shifts `.tran` to `9.823 MHz` (`-1.06%` vs. `.ac`, `+7.53 pF` total equiv. `Ceq`).
- **Open-loop vs. closed-loop base loading (`vx → CB`):** Breaking the loop at `vx → CB` with `Vtest AC 1` isolates `R1 || R2 || Rin,b` (`~8.7 kΩ`) from `C2`, matching the unloaded derivation (`1.642×`, `+4.31 dB`). With the loop closed, base loading adds `~0.11 Ω` equivalent loss, reducing true closed-loop startup gain to `~1.55×` (`~+3.8 dB`).
- **Floating tank DC offset under `uic`:** Without a DC path to ground, `uic` charges through `CO`/`CB` and parks `V(vx)` around `+5.42 V` DC (`3.17–7.68 V`). Adding a `10 MΩ` bleed resistor to ground or using a pulse-kick startup without `uic` re-centers `V(vx)` around `0 V`.

---

## 3. Project Structure

```text
colpitts-oscillator-barkhausen/
├── README.md
├── docs/
│   ├── calculations/
│   │   ├── colpitts-barkhausen.wxmx        # [TODO: upload]
│   │   └── colpitts-derivation.pdf         # [TODO: upload]
│   └── images/
│       ├── block-diagram.png               # [TODO: upload]
│       └── schematic-clean.png             # [TODO: upload]
└── simulation/
    ├── ltspice/
    │   ├── colpitts-closed-loop.asc        # [TODO: upload]
    │   └── colpitts-open-loop-ac.asc       # [TODO: upload]
    └── plots/
        ├── hero-transient-steady.png       # [TODO: upload]
        ├── ac-bode-barkhausen.png          # [TODO: upload]
        ├── ac-bode-wide.png                # [TODO: upload]
        └── transient-startup.png           # [TODO: upload]
```

<!-- Pending upload: uncomment each line once the corresponding PNG is added
![Block diagram](docs/images/block-diagram.png)
![Clean schematic](docs/images/schematic-clean.png)
![AC Bode Barkhausen](simulation/plots/ac-bode-barkhausen.png)
![AC Bode wide](simulation/plots/ac-bode-wide.png)
![Transient startup](simulation/plots/transient-startup.png)
-->

---

## 4. Tools & How to Reproduce

- **Symbolic Math:** wxMaxima (`[TODO: record exact wxMaxima version]`). Open `docs/calculations/colpitts-barkhausen.wxmx` and evaluate all cells to reproduce $T(s)$, $\omega_0$, and $A_{v,\min}$.
- **Circuit Simulator:** LTspice 26 (`Solver = Normal`). Keep `.asc`, optional `.plt`, and any local `.asy`/`.lib` files together in `simulation/ltspice/`.
- **Open-Loop `.ac` Run:** Open `simulation/ltspice/colpitts-open-loop-ac.asc` (loop broken at `vx → CB`, `Vtest AC 1`) and run:
  ```spice
  .ac dec 2000 5Meg 20Meg
  ```
  Use a standalone `WHEN` `.meas` statement compatible with LTspice 26 (do not nest `WHEN` inside another `.meas` expression). *(Exact `.meas` snippet: `[TODO: paste verified .meas directives from .asc]`.)*
- **Closed-Loop `.tran` Run:** Open `simulation/ltspice/colpitts-closed-loop.asc` and run:
  ```spice
  .tran 0 1m 950u 0.5n uic
  .four 9.822616Meg 10 20 V(vc)
  ```
  Check the SPICE Error Log (`Ctrl+L`) for `MIN(V(vc))`, `MAX(V(vc))`, and Total Harmonic Distortion (`THD`) on `V(vc)`.
- **Automation Script (optional):** `[TODO: optionally add Python/PySpice script to parse .log/.raw outputs and plot error %]`.

---

## 5. Key Learnings & Design Trade-offs

- **Startup Margin vs. Waveform Purity:** Split degeneration (`RE1 = 680 Ω` bypassed, `RE2 = 330 Ω` unbypassed) deliberately caps gain near `3.8×` to prevent severe clipping while preserving startup margin (`~+3.8 dB` closed-loop) against `Rser = 1 Ω`.
- **Colpitts vs. Clapp / Hartley Trade-off:** Equal-capacitor Colpitts avoids a tapped inductor (Hartley) and keeps BOM minimal; switching to a **Clapp** topology (series capacitor with `L1`) would reduce sensitivity to `2N2222` junction capacitances (`+7.53 pF` large-signal shift observed here).
- **Loop-Break Measurement Bias:** Breaking the loop naively at `vx → CB` ignores base loading (`~0.11 Ω` equivalent loss), highlighting why **Middlebrook / Tian** injection is required for exact closed-loop gain verification.
- **Initial-Condition Artifacts:** `uic` speeds up oscillation startup in SPICE but injects artificial DC charge on AC-coupled floating nodes; evaluating DC bleed paths removes simulation artifacts without altering the resonant frequency.

---

## 6. Known Limitations & Next Steps

- [ ] **Upload repository assets:** Add `.wxmx`, `.pdf`, `.asc`, optional `.plt`, and exported `.png` plots, then remove `.gitkeep` placeholders and uncomment verified image embeds.
- [ ] **Complete harmonic distortion check:** Run `.four 9.822616Meg 10 20 V(vc)` on `colpitts-closed-loop.asc` and record THD plus dominant harmonics in Section 1.
- [ ] **Document damped loop equation:** Paste the closed-form `T(s)` expression including `Rser = 1 Ω` into Section 2.2.
- [ ] **Loop-gain & PVT sensitivity:** Compare the `vx → CB` open-loop break against a Middlebrook/Tian probe and run `.step` corners (`β = 100–300`, temperature, and `L1`/`C1`/`C2` tolerances).
- [ ] **Clean startup setup:** Evaluate a `10 MΩ` bleed resistor or pulse kick without `uic` to eliminate the `+5.42 V` DC offset on `V(vx)`.
- [ ] **Finalize references:** Fill in verified edition, year, and chapter metadata in Section 7.

---

## 7. References

- B. Razavi, *Fundamentals of Microelectronics* — `[TODO: verify edition, year, chapter]`.
- B. Razavi, *RF Microelectronics* — `[TODO: verify edition, year, chapter]`.
- A. S. Sedra and K. C. Smith, *Microelectronic Circuits* — `[TODO: verify edition, year, chapter]`.
- R. L. Boylestad and L. Nashelsky, *Electronic Devices and Circuit Theory* — `[TODO: verify edition, year, chapter]`.
- Analog Devices, *LTspice Documentation* — `[TODO: verify exact document title/version/URL]`.