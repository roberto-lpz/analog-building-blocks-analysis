# AGENTS.md — Repository Rules (OpenCode)

## Portfolio context
- Repository: `analog-building-blocks-analysis` (Roberto López Rodríguez, `github.com/roberto-lpz`).
- Purpose: portfolio analyses of analog/RF building blocks (symbolic derivation + SPICE validation) for IC layout, analog/RF circuit design, PCB design, and embedded systems.
- Documentation language: concise, active-voice technical English.

## Workflow
- **Plan first:** inspect the working tree and Git status before changing files; propose a mapping/plan and wait for explicit approval before creating, moving, renaming, editing, or deleting files.
- **Branch-first workflow:** work on `portfolio-cleanup` (or a dedicated feature branch). Never commit or work directly on `main`.
- Keep changes scoped to this repository directory. Do not read or reference files outside it, and never touch `.env`, keys, or credentials.

## Protected paths and assets
- Do not delete or silently overwrite existing simulation/calculation/image assets: `*.asc`, `*.plt`, `*.asy`, `*.lib`, `*.wxmx`, `*.pdf`, `*.png`. If a move/rename is needed, provide a `Current Path -> Proposed Path -> Action` mapping and wait for approval.
- Keep LTspice schematics/plots/models together in `simulation/ltspice/` (`.asc`, `.plt`, local `.asy`/`.lib`) so relative paths do not break.
- Never commit LTspice generated outputs: `*.raw`, `*.log`, `*.op.raw`, `*.fft`, `*.net`, `*.db`. If already tracked, propose `git rm --cached <file>` (keep local copy) and wait for approval.

## Documentation and verification
- Use only verified numbers/results from calculations or simulations; mark unconfirmed items as `TBD` (do not invent missing data, edition years, or files).
- Verify every internal Markdown image/link path matches the actual repository filename/structure; do not claim missing assets exist.
- Do not run `git commit` or `git push` unless explicitly requested.

## Banned commands/actions
- No destructive commands: `rm -rf`, `git push --force`, `git reset --hard`, `sudo`.
- No bulk overwrite/delete of project assets. No silent history rewrites.
