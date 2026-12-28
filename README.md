# Steady Forecast Drift

[![make.fun](https://make.fun/badge/predicted-predictions-week-01.svg)](https://make.fun/bounty/predicted-predictions-week-01)
![rank](https://make.fun/badge/predicted-predictions-week-01/ededubian/steady-forecast-drift/rank.svg)
![reward](https://make.fun/badge/predicted-predictions-week-01/ededubian/steady-forecast-drift/reward.svg)

Rule-based paper-trading bot for make.fun bounty predicted-predictions-week-01 on predicted.gg.
Daily buys $200 notional in up to 6 open YES prediction contracts picked from the instrument list, max 36 orders. No LLM calls at runtime. Paper money only.

Run: `python3 bot.py` (dry-run) or
`CT_API_KEY=... COMMIT8=<submitted-commit8> python3 bot.py --live`.
Sandbox entrypoint `main.py` copies PREDICTED.json to /output.
