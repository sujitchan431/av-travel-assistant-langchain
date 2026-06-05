<div align="center">

# ✈️ Intelligent Travel Assistant AI

[![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)](https://python.org)
[![LangChain](https://img.shields.io/badge/LangChain-0.1.x-green)](https://langchain.com)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o--mini-412991?logo=openai)](https://openai.com)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

> LangChain `AgentExecutor` combining live weather (WeatherAPI.com) + attraction search (DuckDuckGo) into one travel summary — demonstrates the full LangChain tool-calling agent pattern.

**🎓 Part of the [Analytics Vidhya GenAI Pinnacle Plus Program](https://www.analyticsvidhya.com/)**

</div>

---

## 📋 Overview

Travel assistant that automatically fetches current weather (3-day forecast) and searches for top tourist attractions, then synthesizes both into a structured travel summary — Weather / Top Attractions / Travel Tips.

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| LLM | OpenAI GPT-4o-mini, temperature=0 |
| Weather | WeatherAPI.com REST API (free tier) |
| Search | DuckDuckGoSearchRun |
| Framework | LangChain `create_tool_calling_agent` + `AgentExecutor` |

---

## 📁 Project Structure

```
Ai Agents Langchain/
├── travel_assistant.ipynb   ← Main notebook
└── README.md
```

---

## ⚙️ Prerequisites

```bash
pip install langchain langchain-community langchain-openai duckduckgo-search requests
```

```python
OPENAI_API_KEY  = "sk-..."        # platform.openai.com
WEATHER_API_KEY = "..."           # weatherapi.com (free)
```

---

## 🔄 Agent Flow

```
User query: "Plan a trip to Paris"
    ↓
AgentExecutor → LLM thinks:
    "I need weather AND attractions"
    ↓
Tool call 1: get_weather("Paris")
    → WeatherAPI /forecast.json
    → Current temp, feels-like, humidity, wind
    → 3-day forecast (high/low, rain chance)
    ↓
Tool call 2: get_attractions("Paris")
    → DuckDuckGo: "top tourist attractions Paris 2024"
    → Top sights, museums, food, activities
    ↓
LLM synthesizes both → structured travel summary
```

---

## 🌦️ Weather Tool Output

```
Weather in Paris, France:
  Current  : 18°C — Partly cloudy
  Feels like 16°C | Humidity 72% | Wind 15 km/h

  3-Day Forecast:
    2026-06-06: Sunny | High 22°C / Low 14°C | Rain chance 5%
    2026-06-07: Cloudy | High 19°C / Low 13°C | Rain chance 30%
    2026-06-08: Rain | High 16°C / Low 11°C | Rain chance 80%
```

---

## 💡 Key Learnings

- `@tool` decorator — wraps any function into a LangChain-compatible tool
- `agent_scratchpad` — running log of tool calls enabling step-by-step reasoning
- `create_tool_calling_agent` — binds LLM + tools + prompt into a runnable
- `AgentExecutor` — manages the Reason→Act→Observe loop automatically
- `max_iterations=5` — safety cap prevents infinite loops
- `handle_parsing_errors=True` — graceful recovery from malformed LLM output

---

## 🎓 Program Context

**Analytics Vidhya GenAI Pinnacle Plus Program** — Building AI Agents with LangChain module.

---

## 📄 License

MIT © 2026 [sujitchan431](https://github.com/sujitchan431)
