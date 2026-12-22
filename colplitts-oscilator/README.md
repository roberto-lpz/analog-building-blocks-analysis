# 10 MHz BJT Colpitts Oscillator — Barkhausen Derivation & LTspice Validation

> Symbolic third-order loop-gain derivation in **wxMaxima** using the **Barkhausen criterion**, translated to standard **E24** components with partial emitter degeneration and validated in **LTspice** (`2N2222`, `Rser = 1 Ω`): open-loop **+4.31 dB (`1.64×`) at 9.928 MHz (`0.00°`)**, steady-state oscillation at **9.823 MHz** (`-1.45%` vs. E24 ideal).

![LTspice Steady-State Waveform](plots/transient-steady-state.png)

## 1. Overview & Design Goals
- **Target frequency:** $f_0 = 10\text{ MHz}$ ($L = 1\ \mu\text{H}$, $C_1 = C_2 = 506.6\text{ pF}$ → E24: $510\text{ pF}$, ideal $f_0 = 9.967\text{ MHz}$).
- **DC bias strategy:** Centered load-line swing ($V_{CC} = 12\text{ V}$, $V_{CEQ} \approx 5\text{ V}$, $I_{CQ} \approx 3\text{ mA}$) using a stiff divider (`30 kΩ / 15 kΩ`) that limits $I_C$ variation to `< 7%` across $\beta = 100\text{–}300$.
- **Controlled loop gain:** Split emitter resistance ($R_E = R_{E1} + R_{E2}$, bypassing only $R_{E1}$) sets $A_v \approx 4$ (`3.84` with E24) instead of fully bypassing $R_E$ ($A_v \gt 150$), preventing hard clipping while overcoming realistic inductor loss (`Rser = 1 Ω`, $Q_L \approx 63$).

## 2. Symbolic Barkhausen Analysis (wxMaxima)
Neglecting $r_o$ and assuming an unloaded base ($R_1 \parallel R_2 \parallel R_{in,b} \approx 8.7\text{ k}\Omega \gg X_{C2} = 31.2\ \Omega$):

$$g_m' = \frac{\beta}{h_{ie} + (\beta + 1)R_{E2}} \approx \frac{1}{r_e + R_{E2}}, \qquad A_v = g_m' R_C$$

$$T(s) = \frac{v_x}{v_i}(s) = \frac{-A_v}{C_1 C_2 L R_C s^3 + C_2 L s^2 + (C_1 + C_2)R_C s + 1}$$

For $s = j\omega$, zeroing $\operatorname{Im}\{D(j\omega)\}$ with $\operatorname{Re}\{D(j\omega)\} \lt 0$ gives:

$$\omega_0 = \frac{1}{\sqrt{L C_{eq}}}, \quad C_{eq} = \frac{C_1 C_2}{C_1 + C_2}, \quad A_{v,\min} = \frac{C_2}{C_1}$$

Including inductor series resistance `Rser = 1 Ω` yields an exact unloaded loop gain of $|T(j\omega_0)| = 1.643$ (`+4.31 dB`) using the `.op` transconductance ($A_v = 3.825$)—matching the `.ac` simulation within `0.01 dB`.

## 3. Calculation vs. LTspice Simulation

| Parameter | Ideal Target | E24 Hand Calc | LTspice (`2N2222`, `Rser = 1 Ω`) | Error / Notes |
| :--- | :---: | :---: | :---: | :--- |
| $I_{CQ}$ | `3.00 mA` | `3.10 mA` | `3.12 mA` | `+0.6%` vs. E24 |
| $V_{CEQ}$ | `5.00 V` | `4.83 V` | `4.78 V` | `-1.0%` vs. E24 |
| $V_{BEQ}$ | `0.70 V` | `0.70 V` | `0.685 V` | `-2.2%` |
| Unloaded $A_v$ | `4.00` | `3.84` | `3.825` (from `.op`) | `-0.4%` vs. E24 |
| Open-loop $f_{0,\text{ac}}$ | `10.00 MHz` | `9.967 MHz` (`510 pF`) | `9.928 MHz` (`0.00°`) | `-0.39%` vs. E24 (`+1.98 pF` $C_{eq}$) |
| Startup loop gain $\|T(j\omega_0)\|$ | `4.00` (lossless) | `1.643` (`+4.31 dB`) | `1.642` (`+4.31 dB`) | `-0.01 dB` (`-0.1%`, unloaded open-loop) |
| Steady-state $f_{\text{osc}}$ | `10.00 MHz` | `9.967 MHz` (`510 pF`) | `9.823 MHz` (`.tran`) | `-1.45%` vs. E24 (`-1.06%` vs. `.ac`) |
| Collector swing $V_{c,pp}$ | — | — | `[Confirm: ~4.57 Vpp (5.35–9.92 V)]` | Active region |
| Feedback swing $V_{x,pp}$ | — | — | `4.51 Vpp` (`3.17–7.68 V`) | `+5.42 V` DC offset from `uic` |

### Why Simulation Differs From Ideal Math
- **Two-stage frequency shift:** `Rser = 1 Ω` alone raises $f_0$ by only `+0.02%`. The small-signal `.ac` crossing drops to `9.928 MHz` (`+1.98 pF` equiv. $C_{eq}$) from linear `2N2222` junction capacitances, while large-signal `.tran` oscillation settles lower at `9.823 MHz` (`+7.53 pF` total equiv. $C_{eq}$) as voltage-dependent $C_{bc}$/Miller capacitance increases over the full swing.
- **Open-loop vs. closed-loop loading:** Breaking the loop at `vx → CB` isolates `R1 || R2 || Rin,b` (`~8.7 kΩ`) from `C2` during `.ac`, matching the unloaded derivation (`1.64`). With the loop closed, base loading adds `~0.11 Ω` equivalent loss, putting true closed-loop startup gain near `~1.55` (`+3.8 dB`).
- **DC offset on `V(vx)` under `uic`:** Without a bleed resistor to ground, `uic` lets `CO` and `CB` act as a capacitive divider at $t = 0$, biasing the floating tank node near `+5.42 V` DC. Adding a `10 MΩ` resistor to ground or using a pulse kick without `uic` re-centers `V(vx)` at `0 V`.

## 4. Files
- `calculations/` — `wxMaxima` derivation (`.wxmx`) & clean PDF notes
- `ltspice/` — `Colplitts.asc` schematic (`Rc=1.3k`, `Re1=680`, `Re2=330`, `R1=30k`, `R2=15k`, `C1=C2=510p`, `Co=Cb=Ce=10n`, `L1=1u`, `Rser=1`)
- `plots/` — Open-loop `.ac` Bode plot and steady-state `.tran` waveform