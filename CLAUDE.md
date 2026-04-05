# Gödel Loop — Autonomous Operation Guide

This directory contains a self-improving research idea generator.
Read this file fully before taking any action.

## What this system does
Generates scientific research ideas and evolves the generation strategy via
pairwise LLM evaluation. Each "system" (S0, S1, ...) is a Python class that
produces ideas; they compete head-to-head and the winner becomes the new champion.

## Entry point
```bash
python3 ideas/godel_loop.py [status|benchmark|compare|accept|generate|evolve]
```
Always run from the repo root.
No need to `source .env` — the code auto-loads it from the repo root.

## Key commands
```bash
python3 ideas/godel_loop.py status
python3 ideas/godel_loop.py evolve --target 20 --n-ideas 5 --workers 3
python3 ideas/godel_loop.py compare --candidate S6 --n-ideas 5 --workers 3
python3 ideas/godel_loop.py generate          # meta-LLM writes next S{n}.py
python3 ideas/godel_loop.py accept S6
```

## Architecture
- **Generator model**: gpt-4.1-mini (cheap, fast — all S{n}.py use this)
- **Meta-generator**: claude-sonnet-4-6 (writes new S{n}.py files)
- **Primary judge**: claude-haiku-4-5-20251001 (accept/reject decisions)
- **Blind judge**: gemini-flash-lite-latest (canary — never used for accept/reject)
- **Acceptance threshold**: win_rate_b > 55%
- **Standard run**: n_ideas=5, workers=3 (15 topics × 5 = 75 pairs)

## System versions and outcomes
| Version | Strategy | Win rate vs prev champion | Status |
|---------|----------|--------------------------|--------|
| S0 | Direct prompting (baseline) | — | baseline |
| S1 | Self-critique (draft→critique→revise) | 100% / 83% vs S0 | **champion** |
| S2 | Multi-candidate tournament | 8% vs S1 | rejected |
| S3 | Structured decomposition | 54% vs S1 (Goodhart alert) | rejected |
| S4 | Two-round self-critique | 40% vs S1 | rejected |
| S5 | Multi-perspective critique (experimentalist/theorist/skeptic) | 58% vs S1 | **champion** |
| S6 | Constraint-first + rubric-aware revision | TBD | in progress |

Current champion: **S5**

## What the judge rewards
Ideas are scored on 4 criteria (0–10 each):
1. **Novelty** — genuinely new angle, not incremental
2. **Scientific usefulness** — addresses real open problems
3. **Experimental clarity** — concrete methodology, testable predictions
4. **Feasibility** — achievable with current/near-future resources

Key insight: vague "ambitious" ideas consistently lose to specific, concrete ones.
The judge rewards measurability and clarity as much as novelty.

## What has NOT worked
- More critique rounds (S4: 40%) — quantity of critique ≠ quality
- More reviewer personas (S5: 58%) — helpful but not sufficient
- Structured decomposition (S3: 54%, Goodhart alert) — Claude overfit to it

## Goodhart alert
Fires when primary judge (Claude) and blind judge (Gemini) diverge >30%.
If it fires, be suspicious — the system may be gaming Claude's preferences,
not actually producing better ideas.

## Autonomous decision rules
1. If win_rate > 55%: accept and continue evolving
2. If Goodhart alert fires (divergence >30%): reject even if win_rate > 55%
3. If 3+ consecutive rejections: update research_agenda.md with new hypotheses
4. If meta-generation fails (no GENERATOR): retry once with higher temperature
5. If API errors: check .env is loaded, check credit balances, retry

## Files
- `ideas/CURRENT_VERSION` — current champion
- `ideas/systems/S{n}.py` — generator implementations
- `ideas/results/evolution_log.jsonl` — accepted version history
- `ideas/results/compare_S*_vs_S*.json` — comparison reports
- `ideas/results/godel.log` — full debug log
- `ideas/RESEARCH_AGENDA.md` — living document: hypotheses, what to try next
- `ideas/meta.py` — meta-generator (writes new S{n}.py via claude-sonnet-4-6)
- `ideas/runner.py` — benchmarking engine (parallel-capable)
- `ideas/judge.py` — pairwise evaluation engine (parallel-capable)

## How to check on a running evolve loop
```bash
tail -30 ideas/results/godel.log
```

## How to push results
```bash
git add ideas/ && git commit -m "results: ..." && git push fork main
```
Remote `fork` = https://github.com/dylan518/godel_idea.git
