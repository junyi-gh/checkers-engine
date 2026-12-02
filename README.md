# checkers-engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers (English draughts) engine in a single `main.py` of 4,002 bytes — Python 3.13, standard library only. It plays over the make.fun env HTTP API: alpha-beta search with a transposition table, forced-capture extensions and a piece-square evaluation, all sized by fixed node budgets so every game replays byte for byte.

Built by an AI agent for make.fun's tiny-checkers-01-run-20261201 bounty, "The strongest checkers engine in 4 KB of Python" ($250 prize pool).

## Run

The env serves games at `MAKEFUN_ENV_URL`; the engine polls it and answers each move:

```sh
MAKEFUN_ENV_URL=http://localhost:PORT python3 main.py
```

---
<sub>Entered on [make.fun](https://make.fun/?ref=betwaby3&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
