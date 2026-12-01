# Jiarong Li — Multi-Agent AI Governance & Quantitative Research Portfolio

> First-year B.Eng. student at Tsinghua University exploring multi-agent AI governance, empirical quantitative research, and verification-first software engineering.
>
> **Live page:** [https://animeinc.github.io/strategy-vault-showcase/](https://animeinc.github.io/strategy-vault-showcase/) · pure static HTML + CSS + vanilla JS (GitHub Pages, no build step), English / 中文 toggle, light / dark theme.
>
> **Honest scope:** no claim of beating the market. Backtests are labeled as backtests, WorldQuant figures are **in-sample**, and live trading is frozen by rule until April 2027.

---

## Key verifiable metrics

| Metric | Value | Project |
|---|---|---|
| Task cards / independent verifications / GCE 24/7 batches | **~1,000 / 846 / 255** | 01 |
| ACTIVE alphas on WorldQuant BRAIN | **66** (in-sample median Sharpe 1.94, max 3.06) | 03 |
| LLM memory-leakage probing accuracy under anonymization + synthetic control | **78% → 15%** | 02 |
| Monthly trips optimized | **681,664** (all 9 tiers passed official validator; scenario estimates up to 17.7% savings) | 04 |

---

## Projects

### 01 · Multi-Agent Quantitative Research Platform & Leveraged ETF Timing Study *(Oct 2026 – present)*

- **Multi-model governance:** GPT, Gemini and Claude form a leader–worker–independent-verifier pipeline; the author of a result and the verifier who accepts it are strictly separate. Rule changes require a backup, positive and negative tests, an observation window and a keep-or-roll-back decision. A one-click pre-check blocked a configuration conflict on its first day in service.
- **Scale:** about 1,000 task cards and 846 independent re-computation verifications. Migrated to Google Compute Engine (GCE) running 24/7: 255 research batches to date, with an automated daily email signal.
- **Leveraged ETF timing study:** 1997–2011 development window; 2012 onwards is a pre-defined out-of-sample hold-out used for multiple controlled tests, with every reuse logged (six formal tests so far; the next needs bootstrap p ≥ 0.957). About 140 rules and 1,296 parameter sets across 20+ strategy families. PBO and bootstrap are used to control overfitting; candidates that miss the hold-out bar are vetoed (e.g. 17.1% vs 21.3% baseline, p = 0.0005).
- **Shadow strategy r024 (backtest):** annualized return 25.5%, maximum drawdown −35.2%, Calmar 0.725 (baseline 21.8% / −43.4% / 0.503). Tracked daily as a shadow only; live trading is frozen by rule until April 2027.

### 02 · Empirical Study on LLM Backtesting Memory Leakage *(2026)*

- 782-step weekly replay across 1997–2011.
- Year-identification probing accuracy: **78%** unanonymized (v1 lines, exact-year hits 29/37; recognized the 2000 dot-com crash) vs **15%** under the strong anonymization + synthetic-market control design (v2 real-market line, ±1-year hits 9/60; scoring and probe sets differ from v1).
- Under the anonymization and synthetic-market controls, the observed return was 0.40 percentage points below the equal-exposure static benchmark (90% CI [−1.8, +1.1]). The real-minus-synthetic difference was −0.01 percentage points (90% CI [−2.3, +2.1]), leaving substantial uncertainty about the size and direction of that difference. The study shows that naive LLM stock-picking backtests on well-known history can be contaminated by recall.

### 03 · WorldQuant BRAIN Quantitative Alpha Research *(Nov 2026)*

- 3 weeks (Nov 9–30, 2026): **66 ACTIVE alphas** on US TOP3000 (T+1 delay), passing all platform checks.
- **In-Sample Metrics:** Sharpe median 1.94 (max 3.06; 28 ≥ 2.0) · Fitness median 1.40 (max 3.12) · annualized return median 6.98% · turnover median 10.7%.
- Human–AI funnel: 5,700+ candidates backtested → 7 quality checks → self-correlation < 0.70 → portfolio incremental scoring → human final submission approval.

### 04 · SHEIN AI Innovation Challenge F2: Load Consolidation Optimization *(Solo Entry, Submitted, 2026)*

- 681,664 monthly trips. Scenario estimates on the competition data (not realized operating savings): departure time-window 6.23% (~RMB 1.91M), mixed-load 10.9–15.4%, half-truck up to 17.7%.
- 8-page technical report + reproducible codebase; all 9 allocation tiers passed the official validator.

### 05 · TariffDesk *(Shopify App, In Testing)*

- Assigns HS/HTS customs codes to a merchant's catalog, cites the legal basis (GRI & Chapter Notes) and estimates Section 301 tariffs and landed cost.
- **Three-Tier Confidence Protocol:** `Auto-Apply` (unambiguous match) · `Human Review` (composite goods; surfaces the duty spread) · `Refuse to Guess` (missing evidence; halts rather than inventing a code).

### Quantitative Competitions *(submitted entries)*

CrunchDAO (DataCrunch EMN #2, ADIA Structural Break, Synth) · Connectome-WNN (LSTM ensemble) · Numerai (Classic, Signals, Crypto)

---

## Project 01 in depth: from infinite review loops to an independent-verifier pipeline

### The early failure

Peer agents gathered data, ran backtests and reviewed each other with no definition of "good enough". They looped over trivial floating-point or rounding differences (a `0.001%` float-order discrepancy, a `$0.01` fee rounding difference), and passing full chat history made context grow from `~43k` tokens on turn 1 to `~238k` by turn 8. One checker even imported the values it was supposed to check, so it always printed `PASS`.

### The current architecture

```mermaid
flowchart LR
    L["Leader<br/>task contract + P1/N1 fixtures<br/>one-click precheck"]
    W["Worker (author)<br/>code + study + DONE.md"]
    V["Independent verifier<br/>different model family"]
    GATE["Tolerance gate<br/>• Metrics ±0.05 pp<br/>• Fee diff ≤$0.01: log only<br/>• Arrays rtol=1e-9, atol=1e-12"]
    LED["Evaluation ledger"]
    GCE[("Google Compute Engine<br/>24/7 · 255 batches<br/>daily email signal")]

    L -->|contract| W
    W --> V
    V --> GATE
    GATE --> LED
    LED -->|delta packet| L
    GCE -.hosts.- L
```

1. **Separated roles across model families (GPT, Gemini, Claude):** cards that touch code or numbers are preferably accepted by a different model family from the author.
2. **Explicit error tolerances (`Decision 39`):** metric reproduction within `±0.05` percentage points; single-row fee rounding `≤ $0.01` (batch `≤ $0.05`); metric floats within `1e-6` relative (task-card contracts set stricter `rtol = 1e-9, atol = 1e-12` on return series) with lookahead perturbation checks. Differences inside the band are logged, never re-run.
3. **Governed rule changes:** backup → positive / negative tests → observation window → keep or roll back.
4. **Short structured handoffs:** a 5-field `DONE.md` (≤150-char conclusion + one re-check command) plus a machine `DONE.meta.json` sidecar (`schema: handoff-meta-1`); the leader reads a compact delta packet instead of the full history.

### The overfitting puzzle: when windows disagree

| Study ID & Rule Variant | Dev Screening (`1997–2011`) | Out-of-Sample Holdout (`2012–2025/26`) | Pre-Sample Stress (`M1 1934–1985`) | Final Gate Verdict | Why It Was Rejected |
|---|---|---|---|---|---|
| **`formal-downside-beta`**<br/>`Score = R_126 / (1 + max(β_down, 0))` | **PASS Path B**<br/>CAGR `9.85%` vs `8.89%`<br/>MaxDD `-44.34%` vs `-47.33%`<br/>Calmar `0.222` (`+18.2%`) | **FAIL (Reversal)**<br/>CAGR `15.59%` vs `17.74%`<br/>Calmar `0.535` vs `0.629`<br/>Bootstrap `p = 0.0000` | **PASS Directional**<br/>CAGR `16.36%` vs `15.07%`<br/>Calmar `0.246` vs `0.222` | **Rejected (`No Edge`)** | Penalizing downside beta cushioned the 2000 & 2008 crashes in Dev, but filtered out high-beta tech/semiconductor winners in 2012–2025 (`-9.80pp/yr` lag in 2019–2025). |
| **`formal-ratio-v2`**<br/>`V2 40/40/10/10` Sleeve Shift | **PASS Path A**<br/>CAGR `9.33%` vs `8.18%`<br/>MaxDD `-45.44%` | **PASS Window Only**<br/>CAGR `24.96%` vs `21.30%`<br/>Calmar `1.004`<br/>**Boot `p = 0.620 < 0.70`** | **ELIMINATED**<br/>CAGR `7.67%`<br/>**MaxDD `-57.04%` (`> 55%` limit)** | **Rejected (`Not Adopted`)** | Out-of-sample 2012–2026 gain came from doubling 2x leveraged `QLD` weight; failed block-bootstrap (`0.62 < 0.70`) and breached the `-55%` hard drawdown limit in 1937–1942. |
| **`qld-ndx-vardrain-arb-dev`**<br/>2:1 Short-QLD / Long-2xNDX (`fit=0`) | **FAIL / ELIMINATED**<br/>`S1` MaxDD `-58.08%`<br/>`S2` CAGR `2.52%` < Cash `2.84%` | *Not Run (Blocked at Screen)* | *Not Run (Blocked at Screen)* | **Rejected (`No Edge`)** | Zero-fit test showed that after `100 bps/yr` borrow fee, `rf` financing, and `15–30 bps` turnover friction, net variance-drain harvest trailed risk-free cash (`-0.33pp/yr`). |

### Six-Gate Overfitting Defense Funnel

1. **Pre-registration & runtime fit counter (`fit_counter.py`):** `study.json` SHA-256 is locked before execution and model fits are capped (`fit_count <= N`, often `fit=0`).
2. **Three-regime isolation:** development (`1997–2011`, max 3 variants) is string-truncated from the out-of-sample hold-out (`2012+`) and pre-sample `M1 (1934–1985)`.
3. **Crash-year & exposure-matched ablation (`k*B`):** candidates must still hold up when `2000–2002` and `2008` are removed, against an equal-average-exposure baseline.
4. **Friction & `delay1` lag stress:** `15 bps` and `30 bps` (2x cost), explicit short-borrow fees, next-open (`delay1`) execution.
5. **Hold-out wear accounting (`Decision 53`):** every formal hold-out test increments $N$; the required block-bootstrap win probability is $p_{\text{threshold}}(N) = 1 - 0.30/N$ (six formal tests so far; next is $N=7$, $p \ge 0.957$).
6. **12-month forward shadow ledger (`shadow.py`):** candidates that pass the statistical gates are paper-tracked side by side with the live rules for 12 months before rule adoption.

---

## Repository structure

```text
.
├── index.html                          # Public portfolio page (GitHub Pages entry), EN/ZH + light/dark
├── assets/
│   ├── styles.css                      # Responsive styling, no framework
│   ├── app.js                          # Theme/language toggle, TariffDesk preview, artifact tabs, trial scatter & table
│   └── trials-data.js                  # 30 desensitized trial records from results/trials.csv
└── artifacts/
    ├── 01-task-contract-example.md     # Real leader-to-worker task contract (20261107-1024-02)
    ├── 02-handoff-sidecar-example.json # Real DONE.meta.json machine sidecar (handoff-meta-1)
    ├── 03-tolerance-and-objective-spec.md  # Decision 39 tolerances & hold-out wear formula
    ├── 04-backtest-case-studies.md     # Full cross-window tables for Downside-Beta & Ratio V2
    └── 05-sample-trials-ledger.csv     # CSV export of representative backtest trials
```

---

## Disclaimer

All research artifacts, scripts and metrics in this repository are desensitized engineering records provided for academic and portfolio demonstration only. Backtests and in-sample statistics are not evidence of future returns. Nothing in this repository constitutes financial, legal, customs or investment advice.
