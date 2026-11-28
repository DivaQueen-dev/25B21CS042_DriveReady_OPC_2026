# Sweet Crumbs AI Assistant

A customer-support assistant for a small home bakery, built step by step over five days. It starts as a single prompt and ends as an agent that uses tools, saves orders and looks answers up in a knowledge base.

Built during the One Person Company AI agents course (23 Nov – 5 Dec 2026).

## What's inside

| Day | Project | What it covers |
|:---:|---|---|
| 1 | [LLM basics + bakery assistant](./Day-1/) | API calls, tokens, temperature, system prompts, prompt injection check |
| 2 | [Chatbot with memory](./Day-2/) | Chat history, pricing in Python, decorators, English/Telugu replies, JSON output |
| 3 | [Chains, tests and first agent](./Day-3/) | LangChain chains, CSV tests, prompt v1 vs v2, first agent |
| 4 | [Tool-calling order agent](./Day-4/) | Tools, Pydantic validation, saving orders to CSV and Google Sheets |
| 5 | [Knowledge base agent](./Day-5/) | ChromaDB, semantic search, separate memory per customer |

Each folder has one notebook (`task.ipynb`) and its own README. Every day also repeats the idea for a second shop (stationery, or a coffee shop on Day 5) as homework.

## Setup

You need Python 3.10+ and a free [Groq](https://console.groq.com) API key.

```bash
cd Day-1                         # or any other Day folder
pip install -r requirements.txt
pip install jupyterlab
cp .env.example .env             # then put your key in .env
jupyter lab
```

Open `task.ipynb` and run the cells from top to bottom.

| Variable | Used in | Purpose |
|---|---|---|
| `GROQ_API_KEY` | all days | Groq API key (required) |
| `GOOGLE_SHEET_ID` | Day 4 | Sheet to save orders in (optional) |
| `GOOGLE_SERVICE_ACCOUNT_FILE` | Day 4 | Path to the service account JSON (optional) |

`.env` is in `.gitignore`, so your keys stay on your machine.

## Things I focused on

- Prices and totals are calculated in Python, the model only reports them.
- If Prompt Guard returns something unreadable, the message is blocked.
- Orders are validated with Pydantic before saving, and always written to a local CSV first.
- Every customer gets their own chat history, and each test runs in a fresh session.
- Tests are CSV files with expected keywords, so a prompt change shows up as a pass rate.

## Structure

```text
Day-1/  task.ipynb  README.md  requirements.txt  .env.example
Day-2/  task.ipynb  README.md  requirements.txt  .env.example
Day-3/  task.ipynb  tests.csv  brightpage_tests.csv  README.md  requirements.txt  .env.example
Day-4/  task.ipynb  README.md  requirements.txt  .env.example
Day-5/  task.ipynb  test.csv  README.md  requirements.txt  .env.example
README.md
```

Prices, hours and FAQ facts are sample data, defined in the notebooks.

## Tech

Python, LangChain, Groq, Pydantic, ChromaDB, gspread.
