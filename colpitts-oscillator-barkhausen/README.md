# 10 MHz BJT Colpitts Oscillator — Barkhausen Derivation & LTspice Validation

Symbolic third-order loop-gain derivation in **wxMaxima** using the **Barkhausen criterion**, translated to standard **E24** components with partial emitter degeneration and validated in **LTspice** (`2N2222`, `Rser = 1 Ω`).
Open-loop `.ac` result: **+4.31 dB (`1.642×`) at 9.928 MHz (`0.00°`)**; steady-state `.tran` oscillation: **9.823 MHz** (`-1.45%` vs. E24 ideal).

<!-- Pending upload: hero image (add file to render)
![LTspice steady-state waveform](simulation/plots/hero-transient-steady.png)
-->
*Hero plot pending upload:* `simulation/plots/hero-transient-steady.png`

## 1. Overview & Design Goals
- **Supply / Q-point target:** `VCC = 12 V`, centered swing with `ICQ ≈ 3.00 mA`, `VCEQ ≈ 5.00 V` (stiff divider to limit `IC` variation across `β = 100–300`).
- **E24 rounding (calculated):** `ICQ = 3.10 mA`, `VCEQ = 4.83 V`, unloaded `Av = 3.84`.
- **Split emitter degeneration rationale:** `RE = RE1 + RE2` with only `RE1` bypassed by `CE` sets a controlled small-signal gain (`Av ≈ 3.8`) instead of fully bypassing `RE` (which would drive very high gain and hard clipping), while preserving enough margin to overcome realistic inductor loss (`Rser = 1 Ω`, `QL ≈ 63`).

## 2. Symbolic Barkhausen Derivation
Neglecting `ro` and assuming an unloaded base at the oscillation frequency (`R1 || R2 || Rin,b ≈ 8.7 kΩ >> X_C2 = 31.2 Ω` at 10 MHz):

$$g_m' = \frac{\beta}{h_{ie} + (\beta + 1)R_{E2}} \approx \frac{1}{r_e + R_{E2}}, \qquad A_v = g_m' R_C$$

$$T(s) = \frac{v_x}{v_i}(s) = \frac{-A_v}{C_1 C_2 L R_C s^3 + C_2 L s^2 + (C_1 + C_2)R_C s + 1}$$

For $s = j\omega$, imposing the Barkhausen phase condition $\operatorname{Im}\{D(j\omega_0)\}=0$ with $\operatorname{Re}\{D(j\omega_0)\} < 0$ gives:

$$\omega_0 = \frac{1}{\sqrt{L C_{eq}}}, \qquad C_{eq} = \frac{C_1 C_2}{C_1 + C_2}, \qquad A_{v,\min} = \frac{C_2}{C_1}$$

With the selected values (`C1 = C2 = 510 pF`, `Ceq = 255.0 pF`, `L1 = 1 µH`), the ideal/E24 target is $f_0 = 9.967\ \mathrm{MHz}$. Including inductor series resistance `Rser = 1 Ω` gives an exact unloaded analytical loop gain of $|T(j\omega_0)| = 1.643\times$ (`+4.31 dB`) using the `.op` transconductance (`Av = 3.825`), matching the LTspice `.ac` measurement within `0.01 dB`.

## 3. Component Selection Rationale

| Item | Selected value | Rationale |
|---|---|---|
| `VCC` | `12 V` | Provides headroom for a centered collector swing around `VCEQ ≈ 5 V`. |
| Q-point (`ICQ`, `VCEQ`) | `ICQ ≈ 3.00 mA` target (`3.10 mA` E24 calc), `VCEQ ≈ 5.00 V` target (`4.83 V` E24 calc) | Centers load-line swing; stiff divider limits `IC` drift over `β` spread. |
| `L1 / Rser` | `1 µH`, `Rser = 1 Ω` (`QL ≈ 63`) | Sets resonator inductance for ~10 MHz with realistic copper loss included in analysis/simulation. |
| `C1 / C2` | `510 pF / 510 pF` (nearest E24 to `506.6 pF`) | Equal capacitive tap (`Av,min = C2/C1 = 1` ideal) with practical E24 values; `Ceq = 255.0 pF`. |
| `RC` | `1.3 kΩ` | Sets collector bias point and small-signal gain with the selected emitter degeneration. |
| `RE2 / RE1` | `RE2 = 330 Ω` (top, unbypassed), `RE1 = 680 Ω` (bottom, bypassed by `CE`) | Split degeneration: `RE2` stabilizes gain/linearity; `RE1` raises DC emitter resistance for bias stability. |
| `R1 / R2` | `30 kΩ / 15 kΩ` | Stiff base divider for `VCC = 12 V` bias target. |
| `CO / CB / CE` | `10 nF / 10 nF / 10 nF` | `CO` output coupling, `CB` feedback coupling, `CE` AC-bypasses `RE1` only. |
| `Q1` | `2N2222` | General-purpose NPN used for LTspice validation of the derived design. |

## 4. Calculation vs. LTspice Simulation

| Parameter | Ideal target | E24 hand calc | LTspice (`2N2222`, `Rser = 1 Ω`) | Error / Notes |
|---|---:|---:|---:|---|
| `ICQ` | `3.00 mA` | `3.10 mA` | `3.12 mA` | `+0.6%` vs. E24 (`.op`) |
| `VCEQ` | `5.00 V` | `4.83 V` | `4.78 V` | `-1.0%` vs. E24 (`.op`) |
| `VBEQ` | `0.70 V` (assumed) | `0.70 V` | `0.685 V` | `-2.2%` (`.op`) |
| `βDC` | — | — | `206.1` | LTspice `.op` (`2N2222` model) |
| Unloaded `Av` (exact) | `4.00` | `3.84` | `3.825` (from `.op`, `re = 8.30 Ω`) | `-0.4%` vs. E24 |
| Open-loop `f_0deg` (`.ac`) | `10.00 MHz` | `9.967 MHz` (`510 pF`) | `9.928 MHz` (`9,928,203.74 Hz`, `0.00°`) | `-0.39%` vs. E24 (`+1.98 pF` equiv. `Ceq`) |
| Startup loop gain `|T(jω0)|` | `4.00` (lossless, idealized) | `1.643×` (`+4.31 dB`, unloaded, incl. `Rser`) | `1.642×` (`+4.31 dB`) | Matches analytical within `0.01 dB` (open-loop, unloaded) |
| Steady-state `f_osc` (`.tran`) | `10.00 MHz` | `9.967 MHz` (`510 pF`) | `9.823 MHz` (`9.8226164 MHz`, `T = 101.81 ns`) | `-1.45%` vs. E24 (`-1.06%` vs. `.ac`, `Ceq,eff = 262.53 pF`, `+7.53 pF`) |
| `Vc_max` | — | — | `9.92 V` | `.tran` (`2N2222`, `Rser = 1 Ω`) |
| `Vc_min` | — | — | `TBD` | Unconfirmed: plot trough reads `~5.35 V`; manual note reported `3.68 V` (verify before publishing) |
| `Vx` swing / offset | — | — | `3.17–7.68 V` (`4.51 Vpp`, `+5.42 V` DC offset) | Caused by `uic` capacitive-divider charging of floating tank island |
| THD | — | — | `TBD` | Not yet measured (`.four` pending) |
| Total DC power | — | — | `40.67 mW` (`PQ1 ≈ 14.9 mW`) | LTspice `.op` |

**Unconfirmed items (kept explicit):** exact `Vc_min`, THD from `.four`, and exact textbook edition/year metadata.

## 5. Why Simulation Differs From Ideal Math
- **Two-stage frequency shift (`9.967 -> 9.928 -> 9.823 MHz`):** `Rser = 1 Ω` alone shifts the ideal frequency by only about `+0.02%`. The small-signal `.ac` zero-crossing lands at `9.928 MHz` (`+1.98 pF` equivalent `Ceq`) due to linearized `2N2222` junction capacitances. Large-signal `.tran` oscillation settles lower at `9.823 MHz` (`-1.06%` vs. `.ac`, `+7.53 pF` total equivalent `Ceq`) as voltage-dependent `Cbc`/Miller capacitance grows over the full swing.
- **Open-loop vs. closed-loop loading at `vx -> CB`:** breaking the loop at `vx -> CB` with `Vtest AC 1` isolates `R1 || R2 || Rin,b` (`~8.7 kΩ`) from `C2`, matching the unloaded derivation (`1.642×`, `+4.31 dB`). With the loop closed, base loading adds roughly `~0.11 Ω` equivalent loss, so true closed-loop startup gain is about `~1.55×` (`~+3.8 dB`).
- **`uic` DC offset on `V(vx)` and fix:** without a DC bleed path to ground, `uic` initializes through the `CO`/`CB` capacitive divider and leaves the floating tank island near `+5.42 V` DC (`Vx = 3.17–7.68 V`). A `10 MΩ` bleed resistor to ground, or a pulse-kick startup without `uic`, re-centers `V(vx)` around `0 V`.

## 6. Reproduction Notes & Files
- **LTspice files (separate):** use separate `.asc` files for closed-loop transient and open-loop AC runs (expected: `simulation/ltspice/colpitts-closed-loop.asc`, `simulation/ltspice/colpitts-open-loop-ac.asc`; optional `.plt` in the same folder). Keep `.asc/.plt` (and any local `.asy/.lib`) together in `simulation/ltspice/`.
- **Solver:** set LTspice Solver to `Normal`.
- **Open-loop AC:** break the loop at `vx -> CB`, inject `Vtest AC 1`, and run `.ac dec 2000 5Meg 20Meg`. Use a standalone `WHEN` `.meas` statement syntax compatible with LTspice 26 (not embedded inside another `.meas` expression).
- **Transient:** run `.tran 0 1m 950u 0.5n uic` (as used for the reported steady-state measurement).
- **Expected local assets (pending upload):**
  - `docs/calculations/colpitts-barkhausen.wxmx`
  - `docs/calculations/colpitts-derivation.pdf`
  - `docs/images/block-diagram.png`
  - `docs/images/schematic-clean.png`
  - `simulation/plots/hero-transient-steady.png`
  - `simulation/plots/ac-bode-barkhausen.png`
  - `simulation/plots/ac-bode-wide.png`
  - `simulation/plots/transient-startup.png`

<!-- Pending upload: plot embeds (uncomment/add when PNGs are available)
![AC Bode Barkhausen](simulation/plots/ac-bode-barkhausen.png)
![AC Bode wide](simulation/plots/ac-bode-wide.png)
![Transient startup](simulation/plots/transient-startup.png)
-->

## 7. References
- B. Razavi, *Fundamentals of Microelectronics* (edition/year TBD; verify before final citation).
- B. Razavi, *RF Microelectronics* (edition/year TBD; verify before final citation).
- A. S. Sedra and K. C. Smith, *Microelectronic Circuits* (edition/year TBD; verify before final citation).
- R. L. Boylestad and L. Nashelsky, *Electronic Devices and Circuit Theory* (edition/year TBD; verify before final citation).
- Analog Devices, LTspice documentation/resources (edition/year TBD; verify specific document/version before final citation).

## 8. Next Steps
- Verify `Vc_min` from the `.tran` waveform/data (resolve `~5.35 V` plot trough vs. `3.68 V` manual note).
- Run `.four` on the steady-state waveform and record THD (currently `TBD`).
- Test a Middlebrook/Tian loop-gain probe method and compare against the `vx -> CB` open-loop break.
- Prototype on breadboard/PCB and measure real coil `Q` and pad/stray capacitance against the simulated model.
