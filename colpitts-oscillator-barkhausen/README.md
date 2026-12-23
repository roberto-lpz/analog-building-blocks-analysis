# 10 MHz BJT Colpitts Oscillator — Barkhausen Derivation & LTspice Validation

Symbolic third-order loop-gain derivation in **wxMaxima** using the **Barkhausen criterion**, translated to standard **E24** components with split emitter degeneration and validated in **LTspice 26.0.1** (`2N2222`, `Rser = 1 Ω`).
Open-loop `.ac` result: **+4.31 dB (`1.642×`) at 9.928 MHz (`0.00°`)**; steady-state `.tran` oscillation: **9.813 MHz** (`-1.54%` vs. E24 ideal, `4.56 Vpp` at collector, **`1.43%` THD**). **Status:** `Simulation Complete` (asset uploads and full PDF report pending).

<!-- Pending upload: uncomment once hero plot is committed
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
| Steady-state `f_osc` (`.tran`) | `10.00 MHz` | `9.967 MHz` | `9.813 MHz` (`9,812,866.08 Hz`, `T = 101.91 ns`) | `-1.54%` vs. E24 (`-1.16%` vs. `.ac`, `Ceq,eff = 263.06 pF`, `+8.06 pF`) |
| `Vc_max` | — | — | `9.93 V` (`9.928 V`) | `.tran` (`MAX(V(vc))`, `plotwinsize=0`) |
| `Vc_min` | — | — | `5.37 V` (`5.368 V`) | `.tran` (`MIN(V(vc))`; `4.56 Vpp` swing, `7.65 V` midpoint, `7.62 V` DC avg) |
| `Vx` swing / DC offset | — | — | `3.17–7.68 V` (`4.51 Vpp`, `+5.42 V` DC) | Caused by `uic` capacitive-divider charging of floating tank island |
| THD (`.four`, `N = 20`) | — | — | **`1.43%` Total** (`1.427%`) / `1.42%` Partial (`H2–H10`) | `H2 = -37.9 dBc` (`1.28%`), `H3 = -49.2 dBc` (`0.35%`), residual `0.11%` |
| Total DC power | — | — | `40.67 mW` (`PQ1 ≈ 14.9 mW`) | LTspice `.op` |

---

## 2. Barkhausen Criterion Analysis

### 2.1 Overview & Design Goals
- **Supply / Q-point target:** `VCC = 12 V`, centered collector swing with `ICQ ≈ 3.00 mA` and `VCEQ ≈ 5.00 V` (stiff voltage divider limits `IC` drift across `β = 100–300`).
- **E24 rounding (calculated):** `ICQ = 3.10 mA`, `VCEQ = 4.83 V`, unloaded `Av = 3.84`.
- **Operating headroom check (`.op`/`.tran`):** With `VCC = 12 V`, `ICQ = 3.12 mA`, `RC = 1.3 kΩ`, and `βDC = 206.1`, the DC node voltages sit at `VCQ ≈ 7.94 V` and `VEQ ≈ 3.17 V`, leaving `~2.20 V` above emitter voltage at `Vc_min = 5.37 V` (no hard saturation).
- **Split emitter degeneration rationale:** `RE = RE1 + RE2`, with only `RE1` AC-bypassed by `CE`, sets a controlled small-signal gain (`Av ≈ 3.8`) instead of fully bypassing `RE` (which would cause excessive gain and hard clipping), while preserving startup margin against inductor loss (`Rser = 1 Ω`, `QL ≈ 63`).

### 2.2 Symbolic Barkhausen Summary
Neglecting `ro` and assuming an unloaded base at 10 MHz (`R1 || R2 || Rin,b ≈ 8.7 kΩ >> X_C2 = 31.2 Ω`), with degenerated stage gain $A_v \approx R_C / (r_e + R_{E2})$, the ideal third-order loop gain is:

$$T(s) = \frac{v_x}{v_i}(s) = \frac{-A_v}{C_1 C_2 L R_C s^3 + C_2 L s^2 + (C_1 + C_2)R_C s + 1}$$

Applying Barkhausen's condition at $s = j\omega_0$ ($\mathrm{Im}(D) = 0$, $\mathrm{Re}(D) < 0$) gives:

$$\omega_0 = \frac{1}{\sqrt{L C_{eq}}}, \qquad C_{eq} = \frac{C_1 C_2}{C_1 + C_2}, \qquad A_{v,\min} = \frac{C_2}{C_1}$$

With `C1 = C2 = 510 pF` (`Ceq = 255.0 pF`) and `L1 = 1 µH`, the ideal E24 frequency is **9.967 MHz**. Adding inductor loss (`Rser = 1 Ω`) with the `.op` gain (`Av = 3.825`) yields **`|T(jω0)| = 1.643×` (`+4.31 dB`)**, matching LTspice `.ac` within **0.01 dB**.

*Full algebraic steps (hybrid-π derivation with `hie`, damped `T(s)` with `Rser = 1 Ω`, and closed-loop base-loading note): see `docs/calculations/colpitts-derivation.pdf` and `docs/calculations/colpitts-barkhausen.wxmx`.*

### 2.3 Component Selection Rationale

| Item | Selected Value | Rationale |
| --- | --- | --- |
| `VCC` | `12 V` | Headroom for a centered collector swing around `VCEQ ≈ 5 V` |
| `L1 / Rser` | `1 µH`, `Rser = 1 Ω` (`1.001 Ω` total in netlist) | Sets ~10 MHz tank inductance (`QL ≈ 63`); `L1` keeps internal `Rser = 1 mΩ` in series with discrete `Rser = 1 Ω` |
| `C1 / C2` | `510 pF / 510 pF` (`Ceq = 255.0 pF`) | Nearest E24 to `506.6 pF`; equal tap (`Av,min = C2/C1 = 1` ideal); `C1` uses `ic=10m` (`10 mV`) startup seed |
| `RC` | `1.3 kΩ` | Sets collector bias and small-signal gain with `RE2` |
| `RE1 / RE2` | `RE1 = 680 Ω` (bypassed), `RE2 = 330 Ω` (unbypassed) | Split degeneration: `RE2` stabilizes gain/linearity; `RE1` adds DC emitter resistance for bias stability |
| `R1 / R2` | `30 kΩ / 15 kΩ` | Stiff base divider for `VCC = 12 V` bias target |
| `CO / CB / CE` | `10 nF / 10 nF / 10 nF` | Output coupling (`CO`), feedback coupling (`CB`), and `RE1` AC bypass (`CE`) |
| `Q1` | `2N2222` | General-purpose NPN (`standard.bjt`) for LTspice validation |

### 2.4 Why Simulation Differs From Ideal Math
- **Two-stage frequency shift (`9.967 → 9.928 → 9.813 MHz`):** `Rser = 1 Ω` alone moves `f0` by only `~+0.02%`. Linearized `2N2222` junction capacitances account for the `.ac` shift to `9.928 MHz` (`+1.98 pF` equiv. `Ceq`), while voltage-dependent `Cbc`/Miller capacitance over large-signal swing shifts `.tran` to `9.813 MHz` (`-1.16%` vs. `.ac`, `+8.06 pF` total equiv. `Ceq`).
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
    │   └── colpitts-open-loop.asc       # [TODO: upload]
    └── plots/
        ├── hero-transient-steady.png       # [TODO: upload]
        ├── transient-startup.png           # [TODO: upload]
        ├── fft-spectrum-steady.png         # [TODO: upload]
        ├── ac-bode-barkhausen.png          # [TODO: upload]
        └── ac-bode-wide.png                # [TODO: upload]
```

<!-- Pending upload: uncomment each line once the corresponding PNG is committed
![Block diagram](docs/images/block-diagram.png)
![Clean schematic](docs/images/schematic-clean.png)
![Transient startup](simulation/plots/transient-startup.png)
![FFT spectrum steady-state](simulation/plots/fft-spectrum-steady.png)
![AC Bode Barkhausen](simulation/plots/ac-bode-barkhausen.png)
![AC Bode wide](simulation/plots/ac-bode-wide.png)
-->

---

## 4. Tools & How to Reproduce (Tables & Plots)

### 4.1 Environment
- **Circuit Simulator:** `LTspice 26.0.1 for Windows` (`standard.bjt` built-in `2N2222` model; `tnom = temp = 27 °C`; integration `method = trap`).
- **Solver Setting:** *Settings / Control Panel → SPICE → Solver* = **`Alternate`** (used for the reported `.tran` and `.four` results).
- **Symbolic Math:** wxMaxima (`[TODO: record exact wxMaxima version]`). Open `docs/calculations/colpitts-barkhausen.wxmx` and evaluate all cells to reproduce $T(s)$, $\omega_0$, and $A_{v,\min}$.
- **File Hygiene:** Keep `.asc`, optional `.plt`, and any local `.asy`/`.lib` files together in `simulation/ltspice/`. Temporary outputs (`*.raw`, `*.log`, `*.op.raw`, `*.fft`, `*.net`, `*.db`) are excluded by `.gitignore`.

### 4.2 Reproducing Closed-Loop `.tran` & `.four` Table Values
1. Open `simulation/ltspice/colpitts-closed-loop.asc`.
2. Verify that these exact directives are active (`uic` works with the `ic=10m` seed on `C1`; `plotwinsize=0` disables waveform compression to avoid artificial `.four` distortion floors):
   ```spice
   .options plotwinsize=0
   .tran 0 1m 950u 0.5n uic
   ;.tran 0 100u 0 0.5n uic
   .meas TRAN V_min MIN V(vc)
   .meas TRAN V_max MAX V(vc)
   .meas TRAN V_pp PARAM V_max - V_min
   .meas TRAN V_avg AVG V(vc)
   .meas TRAN t_r1 WHEN V(vc)=7.62 RISE=460
   .meas TRAN t_r2 WHEN V(vc)=7.62 RISE=480
   .meas TRAN f_osc PARAM 20/(t_r2 - t_r1)
   .four 9.812866Meg 10 20 V(vc)
   ```
3. Run the simulation and open the **SPICE Error Log** (`Ctrl+L`). Because `Tstart = 950u`, LTspice discards the first `950 µs` and maps `950–1000 µs` to `0–50 µs` on the plot axis.
4. Expected log results: `f_osc ≈ 9.813 MHz`, `V_min ≈ 5.37 V`, `V_max ≈ 9.93 V`, `V_pp ≈ 4.56 V`, `V_avg ≈ 7.62 V`, `Partial HD ≈ 1.42%`, `Total HD ≈ 1.43%`. *(Note: matching `.four`'s fundamental to the measured `f_osc` prevents spectral leakage over `N = 20` cycles — a `~0.1%` mismatch previously inflated Total HD to `3.84%`.)*

### 4.3 Reproducing Open-Loop `.ac` Table Values
1. Open `simulation/ltspice/colpitts-open-loop.asc` (feedback loop broken at **`vx → CB`**, `Vtest AC 1` injected into `CB`, output measured at `vx`, no `ic=10m` seed needed; `Solver = Alternate`).
2. Run:
   ```spice
   .ac dec 2000 5Meg 20Meg
   .meas AC f_0deg WHEN ph(V(vx))=0 FALL=1
   .meas AC T_at_0deg FIND V(vx) AT f_0deg
3. Check `Ctrl+L` for `f_0deg ≈ 9.928 MHz` and `T_at_0deg ≈ +4.31 dB (0.00°)`.

### 4.4 Reproducing Each Plot in `simulation/plots/`

| Plot File | Source `.asc` | Trace(s) & Setup | Window / Axis |
| --- | --- | --- | --- |
| `hero-transient-steady.png` | `colpitts-closed-loop.asc` | `V(vc)` (default `Tstart = 950u`, `plotwinsize=0`) | 4–6 cycles (`~0.4–0.6 µs` zoom inside `0–50 µs`) |
| `transient-startup.png` | `colpitts-closed-loop.asc` | Comment `950u` line, uncomment `;.tran 0 100u 0 0.5n uic`; plot `V(vc)` (and `V(vx)` in a second pane if desired) | `0–100 µs` showing exponential growth to steady state |
| `fft-spectrum-steady.png` | `colpitts-closed-loop.asc` | After running with `Tstart = 950u` and `plotwinsize=0`: `View → FFT` on `V(vc)` (dB scale) | Linear X covering fundamental through upper harmonics (e.g., `1–60 MHz` or `1–100 MHz`) |
| `ac-bode-barkhausen.png` | `colpitts-open-loop.asc` | `V(vx)` magnitude (dB) and phase (°) | Zoomed around resonance (`9–11 MHz`), highlighting `0.00°` and `+4.31 dB` |
| `ac-bode-wide.png` | `colpitts-open-loop.asc` | `V(vx)` magnitude (dB) and phase (°) | Full sweep (`5–20 MHz`), confirming a single Barkhausen crossing |

---

## 5. Key Learnings & Design Trade-offs

- **Startup Margin vs. Waveform Purity:** Split degeneration (`RE1 = 680 Ω` bypassed, `RE2 = 330 Ω` unbypassed) deliberately caps gain near `3.8×` to keep THD low (**`1.43%`**) and avoid hard clipping while retaining startup margin (`~+3.8 dB` closed-loop) against `Rser = 1 Ω`.
- **Spectral Leakage in `.four`:** Using `plotwinsize=0`, `0.5 ns` max step, and matching `.four`'s fundamental frequency to the measured `f_osc` eliminated `~3.6%` of artificial leakage error (`3.84% → 1.43%` Total HD).
- **Colpitts vs. Clapp / Hartley Trade-off:** Equal-capacitor Colpitts avoids a tapped inductor (Hartley) and keeps BOM minimal; switching to a **Clapp** topology (series capacitor with `L1`) would reduce sensitivity to `2N2222` junction capacitances (`+8.06 pF` large-signal shift observed here).
- **Loop-Break Measurement Bias:** Breaking the loop naively at `vx → CB` ignores base loading (`~0.11 Ω` equivalent loss), highlighting why **Middlebrook / Tian** injection is required for exact closed-loop gain verification.
- **Initial-Condition Artifacts:** `uic` speeds up oscillation startup in SPICE but injects artificial DC charge on AC-coupled floating nodes (`+5.42 V` on `V(vx)`); DC bleed paths remove simulation artifacts without shifting `f0`.

---

## 6. Known Limitations & Next Steps

- [ ] **Upload repository assets:** Add `.wxmx`, `.pdf`, `.asc`, optional `.plt`, and exported `.png` plots, then remove `.gitkeep` placeholders and uncomment verified image embeds.
- [ ] **Confirm `.ac` directives:** Verify the exact `.meas` syntax and solver match inside `colpitts-open-loop.asc`.
- [ ] **Loop-gain & PVT sensitivity:** Compare the `vx → CB` open-loop break against a Middlebrook/Tian probe and run `.step` corners (`β = 100–300`, temperature, and `L1`/`C1`/`C2` tolerances).
- [ ] **Clean startup setup:** Evaluate a `10 MΩ` bleed resistor or pulse kick without `uic` to eliminate the `+5.42 V` DC offset on `V(vx)`.
- [ ] **Finalize references:** Fill in verified edition, year, and chapter metadata in Section 7 and record the exact wxMaxima version in Section 4.1.

---

## 7. References

- B. Razavi, *Fundamentals of Microelectronics* — `[TODO: verify edition, year, chapter]`.
- B. Razavi, *RF Microelectronics* — `[TODO: verify edition, year, chapter]`.
- A. S. Sedra and K. C. Smith, *Microelectronic Circuits* — `[TODO: verify edition, year, chapter]`.
- R. L. Boylestad and L. Nashelsky, *Electronic Devices and Circuit Theory* — `[TODO: verify edition, year, chapter]`.
- Analog Devices, *LTspice Documentation* — `[TODO: verify exact document title/version/URL]`.