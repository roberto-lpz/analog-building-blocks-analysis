# Analog Building Blocks Analysis

A personal engineering portfolio by Roberto López Rodríguez ([github.com/roberto-lpz](https://github.com/roberto-lpz)) collecting symbolic and SPICE-based analyses of analog/RF building blocks. Each project documents hand/symbolic derivations, component-selection rationale, and LTspice validation with reproducible files.

## Project Index

| Project | Status | Topology | Target | Key Result | Tools |
|---|---|---|---|---|---|
| [`colpitts-oscillator-barkhausen/`](colpitts-oscillator-barkhausen/) | In progress (simulation/docs assets pending upload) | BJT common-emitter Colpitts oscillator (`2N2222`) | 10 MHz, `VCC = 12 V`, `ICQ ≈ 3 mA` | Open-loop `.ac`: `+4.31 dB` at `9.928 MHz` (`0.00°`); `.tran`: `9.823 MHz` steady-state oscillation | wxMaxima, LTspice |

## Repository Layout

```text
analog-building-blocks-analysis/
├── README.md
├── AGENTS.md
├── .gitignore
├── LICENSE
└── colpitts-oscillator-barkhausen/
    ├── README.md
    ├── docs/
    │   ├── calculations/          # wxMaxima source + PDF derivation (pending upload)
    │   └── images/                # block diagram / clean schematic (pending upload)
    └── simulation/
        ├── ltspice/               # .asc/.plt (and local .asy/.lib if needed)
        └── plots/                 # exported simulation plots (pending upload)
```

## License

This repository is licensed under the [MIT License](LICENSE).
