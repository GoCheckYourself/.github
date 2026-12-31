# Go Check Yourself

Workflow: Prepared with the GCY Standard AI-Enabled Workflow (GoCheckYourself.org) under Sonny's direction.

**Open mathematics, machine-checked proofs, and replayable verification kits.**  
*Don't trust. Replay.* — [gocheckyourself.org](https://gocheckyourself.org)

---

## Verification Standard

Every public release published under **Go Check Yourself** carries:

1. **Explicit Evidence Labels** — Every claim is labeled strictly as `PROVED` (formal kernel verification such as Lean 4 / Mathlib or LRAT / HOL4 `cake_lpr`), `COMPUTED` (exact integer, interval, or rational certificate replay), `CITED`, `CONJECTURED`, or `OPEN`.
2. **Standalone Offline Replay** — Self-contained source, pinned toolchains, and deterministic `SHA256SUMS` manifests so any reader can verify every result on their own machine without trusting prose.
3. **Planted Negative Controls & Independent Clean-Room Audits** — Verification suites include deliberate fault-injection tests and non-author mutation checks (`0` surviving mutations required prior to release).

---

## Selected Verified Repositories

| Area | Repository | Evidence & Kernel |
|---|---|---|
| **Analytic Number Theory** | [`SonnyChecksIn/riemann-zeta-zeros-lean4`](https://github.com/SonnyChecksIn/riemann-zeta-zeros-lean4) | `PROVED` · Lean 4 / Mathlib (`0` `sorry`) — Five unconditional lower bounds on distinct (`83.919%`), simple (`67.838%`), simple critical-line (`67.356%`), average (`83.678%`), and simple-or-critical-line (`88.949%`) zeros of `Complex.riemannZeta` |
| **Additive Combinatorics** | [`SonnyChecksIn/erdos36-1b-bounds`](https://github.com/SonnyChecksIn/erdos36-1b-bounds) | `COMPUTED` · Exact rational & LP certificates — Lower (`> 0.3807603`) and upper (`<= 0.380854836212434234914149`) bounds for Erdős Problem #36 ($C_{1b}$) |
| **Combinatorics on Words** | [`SonnyChecksIn/chvatal-sankoff-31a-projected`](https://github.com/SonnyChecksIn/chvatal-sankoff-31a-projected) · [`chvatal-sankoff-31b-buffer13`](https://github.com/SonnyChecksIn/chvatal-sankoff-31b-buffer13) | `COMPUTED` · Dual independent C++17 exact integer checkers — Binary ($C_{31a} < 0.816691314734210$) and larger-alphabet ($q = 28..44$) Chvátal–Sankoff upper bounds |
| **String Metrics** | [`SonnyChecksIn/edit-distance-91a-paired`](https://github.com/SonnyChecksIn/edit-distance-91a-paired) | `COMPUTED` · Exact rational pricing certificate — Binary edit-distance constant lower bound ($C_{91} > 0.282376637973863390$) |
| **Verification Tooling** | [`SonnyChecksIn/cert-tighten-mcp`](https://github.com/SonnyChecksIn/cert-tighten-mcp) | `COMPUTED` · Zero-dependency, zero-float exact certificate tightening & rational log-enclosure server |
