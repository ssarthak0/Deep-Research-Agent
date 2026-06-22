# Deep Research Agent

A multi-agent research pipeline that plans web searches, gathers findings, synthesizes a detailed markdown report, and emails the results. The project is built on the [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) and exposes a simple [Gradio](https://gradio.app/) web UI for interactive use.

## Features

- **Automated research planning** — breaks a topic into targeted web search queries
- **Parallel web search** — runs multiple searches concurrently via the OpenAI hosted `WebSearchTool`
- **Report synthesis** — produces a long-form markdown report with summary and follow-up questions
- **Email delivery** — formats and sends the report as HTML via SendGrid
- **Trace visibility** — links to OpenAI platform traces for debugging and observability

## Architecture

The app uses a coordinator (`ResearchManager`) that orchestrates four specialized agents:

```
User query
    │
    ▼
┌─────────────┐
│ Planner     │  → generates ~3 web search queries
└──────┬──────┘
       ▼
┌─────────────┐
│ Search      │  → runs searches in parallel, returns summaries
└──────┬──────┘
       ▼
┌─────────────┐
│ Writer      │  → produces structured markdown report
└──────┬──────┘
       ▼
┌─────────────┐
│ Email       │  → sends HTML email via SendGrid
└─────────────┘
```

| File | Role |
|------|------|
| `deep_research.py` | Gradio UI entry point |
| `research_manager.py` | Orchestrates the full research pipeline |
| `planner_agent.py` | Plans web search queries from the user topic |
| `search_agent.py` | Executes web searches and summarizes results |
| `writer_agent.py` | Writes the final markdown report |
| `email_agent.py` | Formats and sends the report by email |

## Prerequisites

- **Python 3.10+**
- **[uv](https://docs.astral.sh/uv/)** package manager
- **OpenAI API key** with access to models that support the Responses API and hosted web search (e.g. `gpt-4o-mini`)
- **SendGrid API key** and a verified sender address (for email delivery)

## Setup

### 1. Clone and enter the project

```bash
cd Deep-Research-Agent
```

### 2. Install dependencies with uv

```bash
uv sync
```

### 3. Configure environment variables

Copy the example env file and fill in your API keys:

```bash
cp .env.example .env
```

Edit `.env` with your credentials (see [Environment variables](#environment-variables) below).

### 4. Configure email addresses (optional)

Update the sender and recipient in `email_agent.py` to match your verified SendGrid sender and desired inbox.

## Usage

Launch the Gradio UI:

```bash
uv run python deep_research.py
```

The app opens in your browser. Enter a research topic, click **Run**, and watch status updates stream in until the final report appears.

## Environment variables

| Variable | Required | Description |
|----------|----------|-------------|
| `OPENAI_API_KEY` | Yes | OpenAI API key used by all agents and hosted web search |
| `SENDGRID_API_KEY` | Yes | SendGrid API key for sending the research report by email |

See `.env.example` for a template.

## How it works

1. **Plan** — The planner agent receives your query and returns a structured list of search terms with reasoning.
2. **Search** — Each search runs asynchronously; the search agent uses `WebSearchTool` to fetch and summarize web results.
3. **Write** — The writer agent combines all summaries into a detailed markdown report (outline, body, short summary, follow-up questions).
4. **Email** — The email agent converts the report to HTML and sends it through SendGrid.

Progress is streamed to the Gradio UI. A trace URL is also printed for inspection on the [OpenAI Traces dashboard](https://platform.openai.com/traces).

## Project structure

```
Deep-Research-Agent/
├── deep_research.py      # Gradio UI
├── research_manager.py   # Pipeline orchestration
├── planner_agent.py      # Search planning agent
├── search_agent.py       # Web search agent
├── email_agent.py        # Email delivery agent
├── writer_agent.py       # Report writing agent
├── .env.example          # Environment variable template
└── README.md
```

## Notes

- Web search requires the OpenAI hosted `WebSearchTool` and is only supported with compatible OpenAI models via the Responses API.
- Email sending depends on SendGrid; ensure your sender address is verified in your SendGrid account.
- Failed individual searches are skipped so the pipeline can continue with available results.

## License

Add your license here.
