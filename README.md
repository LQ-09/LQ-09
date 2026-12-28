# Ling Qi

Quantitative trading research, strategy implementation and execution engineering.

## Current work

### IBKR Systematic Trading (Paper + small live)

**Python · ib_async / IBKR API · SQLite · options & equities**

A self-built pipeline that takes a strategy from research to execution: closed-bar signals (breakout rules), live bid/ask checks, cost and account-risk admission, then orders with mandatory take-profit / stop-loss. Equity live and Paper runners share one run loop and identical rules for side-by-side comparison.

Recent work (Nov–Dec 2026):
- Options: wait for model Greeks and solve IV from mid before breakeven-based contract ranking; per-tick quote logging for traded contracts.
- Reliability: Gateway guard with auto-recovery and memory checks, watcher resume after outages, broker-fill reconciliation, pre-close flatten with stepped limits, 15-minute health/alert mail.
- Research: option-chain and SPY/QQQ snapshot recorder, read-only gap-down forward shadow recorder (no orders), overnight-vs-intraday and overnight-momentum studies, short-vol feasibility from recorded data.

Iterated from daily post-close reviews. Core strategy code and parameters are private; no performance claims are made here.

### [Agent Control Center — Native Multi-Agent Workspace](https://github.com/LQ-09/multi-agent-control-center)

**Tauri 2 · React / TypeScript · Python · SQLite**

An open-source native desktop app for coordinating Codex CLI, Claude Code and compatible text-model APIs through planning, execution and review. Start on one computer and add SSH execution environments when needed, with task timelines, structured handoffs and explicit acceptance of results.

The current preview includes an Apple Silicon macOS app, signed in-app updates, Chinese/English interfaces and adjustable text sizes. Account usage panels display CLI-reported subscription limits when available, and task-level model/effort controls support configurable agent defaults. Later releases added automatic Windows routing with safe local fallback, explicit step retry and task recovery (latest: v0.14.0, Nov 2026).

[Source and setup guide](https://github.com/LQ-09/multi-agent-control-center#readme) · [Download releases](https://github.com/LQ-09/multi-agent-control-center/releases)

## Earlier projects

- [Polymarket](https://github.com/LQ-09/PolyMarket): order-book collection and paired binary-contract opportunity research (Python, REST/WebSocket); simulation only, no orders.
- [Crypto](https://github.com/LQ-09/Crypto): standardized factors with quantile long/short sizing and cost-aware backtests (pandas/NumPy).

---

Maintained by [Ling Qi](https://github.com/LQ-09).
