# Lab-12: Agent Development using MCP and Cursor AI

Trip Planning Agent — Streamlit + LangChain (MCP-style multi-step reasoning and tool usage).

## Run the app

```bash
cd lab12-agent-mcp
pip install -r requirements.txt
streamlit run app.py
```

## Configuration

- **LLM**: Choose Gemini (default), Llama3, or Mistral in the sidebar.
- **Gemini**: Set `GOOGLE_API_KEY` or `GEMINI_API_KEY` in a `.env` file or enter in the UI.
- **Llama/Mistral**: Requires [Ollama](https://ollama.com) running locally (`ollama pull llama3`, `ollama pull mistral`).
- **Weather**: Set `OPENWEATHER_API_KEY` in `.env` for real weather; otherwise mock data is used.
- Flights, hotels, and attractions use **mocked/simulated data** (see in-code comments).

## Example prompts

- "Plan a 3-day trip to Tokyo in May"
- "Plan a 2-day trip to Udaipur in May"

## Output sections

The agent produces: city significance, travel dates, current weather, forecast, flight options, hotel options, and a day-wise trip plan.
