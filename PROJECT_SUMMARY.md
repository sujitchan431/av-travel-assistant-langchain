# Ai Agents Langchain — Intelligent Travel Assistant

## Project Overview

LangChain tool-calling agent that acts as an **Intelligent Travel Assistant**. Given any destination, it fetches live weather forecasts from WeatherAPI.com and searches for top tourist attractions via DuckDuckGo, then synthesizes both into a structured travel summary.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| LLM | OpenAI `gpt-4o-mini`, temperature=0 |
| Tools | Custom `@tool` decorator (WeatherAPI.com), DuckDuckGoSearchRun |
| Agent | LangChain `create_tool_calling_agent` + `AgentExecutor` |
| Format | Jupyter Notebook |

## File Structure

```
Ai Agents Langchain/
├── travel_assistant.ipynb   ← Main notebook
├── travel_assistant.zip     ← Submitted copy
└── Assignment PDF           ← Problem statement
```

## Agent Architecture

```
User Query (destination)
    ↓
AgentExecutor
    ↓
[LLM: gpt-4o-mini] ── reasons: "I need weather AND attractions"
    ├── Tool call: get_weather("Paris")     → WeatherAPI.com REST
    └── Tool call: get_attractions("Paris") → DuckDuckGo search
    ↓
[LLM synthesizes both results]
    ↓
Final travel summary: Weather | Top Attractions | Travel Tips
```

## Custom Tools

### `get_weather(location)`
- Calls WeatherAPI.com `/forecast.json`
- Returns: current temp, feels-like, humidity, wind + 3-day forecast (high/low, rain chance)

### `get_attractions(city)`
- Wraps `DuckDuckGoSearchRun` with query: `"top tourist attractions in {city} 2024"`
- Returns: text summary of landmarks, museums, food, activities

## Prompt Design

System prompt enforces:
1. ALWAYS call `get_weather` first
2. ALWAYS call `get_attractions`
3. Format output: Weather / Top Attractions / Travel Tips sections

`agent_scratchpad` placeholder passes tool call history back to LLM for step-by-step reasoning.

## Key Concepts Demonstrated

- `@tool` decorator for custom API tool
- `agent_scratchpad` — running log of observations enabling ReAct-style reasoning
- `AgentExecutor` with `max_iterations=5` safety cap
- `verbose=True` for step-by-step visibility

## Work Completed

- [x] Custom WeatherAPI.com tool with 3-day forecast
- [x] DuckDuckGo attractions search tool
- [x] LangChain tool-calling agent with prompt template
- [x] AgentExecutor with error handling + iteration cap
- [x] Demo with Paris + Tokyo + interactive input cell
- [x] Architecture diagram + reasoning walkthrough in notebook

## Complexity

**Medium** — LangChain `create_tool_calling_agent` pattern with 2 custom tools. Notable: WeatherAPI HTTP integration, dual-tool parallel reasoning.
