# TradeGuard 🛡️

> **Plug-and-play LLM risk management module for autonomous trading bots**
> 🚧 **Concept / design document** — the code for this project is not published yet. This README describes the target design.

[![Python](https://img.shields.io/badge/Python-3.12-3572A5?style=flat-square)](https://python.org)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Design_stage-yellow?style=flat-square)]()

TradeGuard is a drop-in risk management layer for Python trading bots. Three protection layers: LLM pre-trade filter, dynamic sizing by risk profile, and automatic circuit-breaker on drawdown. Fail-open by design.

---

## ✨ Features

- **LLM pre-trade filter** — context-aware trade validation
- **Dynamic sizing** — position size adapted to risk score
- **Circuit-breaker** — auto-pause on drawdown threshold
- **Fail-open** — bot keeps trading if LLM is unavailable
- **SQLite audit log** — full decision trail
- **Drop-in integration** — 3 lines to add to any bot

---

## 🚀 Integration

```python
from tradeguard import TradeGuard

guard = TradeGuard(config="tradeguard.toml")

# In your bot's trade loop:
decision = await guard.evaluate(trade_signal)
if decision.approved:
    size = decision.recommended_size
    await execute_trade(signal, size=size)
```

---

## ⚙️ Configuration

```toml
[llm]
provider = "groq"
model = "llama-3.3-70b-versatile"
fail_open = true

[risk]
max_drawdown_pct = 15.0
max_position_usd = 100.0
circuit_breaker_cooldown_minutes = 30

[sizing]
base_size_usd = 20.0
min_multiplier = 0.5
max_multiplier = 2.0
```

---

## 📁 Structure

```
tradeguard/
├── tradeguard/
│   ├── __init__.py
│   ├── guard.py           # Main interface
│   ├── filter.py          # LLM pre-trade filter
│   ├── sizer.py           # Dynamic sizing
│   ├── circuit.py         # Circuit breaker
│   └── db.py              # SQLite audit log
├── examples/
│   └── bot_integration.py
└── pyproject.toml
```

---

## 📄 License

MIT — Guillaume Marty · [high-altitude-ai](https://github.com/high-altitude-ai)