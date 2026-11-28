# Day 3: Chains, testing and your first agent

**Notebook:** `task.ipynb`

## What it does

- builds a chain with `prompt | model | parser`
- adds memory with `MessagesPlaceholder`
- runs tests from a CSV (question + expected keyword)
- compares prompt v1 and v2, and a low and high temperature
- a small guide on plain code vs one LLM call vs an agent
- first agent with `create_agent` and one tool, compared with a plain chain

## Files

| File | Purpose |
|---|---|
| `task.ipynb` | Everything above |
| `tests.csv` | 10 bakery test cases |
| `brightpage_tests.csv` | 6 stationery test cases (homework) |

The test files have two columns, `question` and `must_include`. A test passes if the reply contains the keyword, ignoring case. For several accepted answers use `|`, like `check|not sure`.

## Run

```bash
pip install -r requirements.txt
cp .env.example .env      # add your Groq key
jupyter lab
```

Open `task.ipynb` and run it top to bottom. The bakery part makes around 50 model calls, so it pauses between them. If you hit a rate limit, wait a minute and run the cell again.

## What to look for

- The memory demo should remember the name on the second turn.
- The results table shows the pass rate for each prompt version and temperature. v2 at low temperature is usually the most stable.
- At temperature 1.0 you'll usually see more different wordings of the same answer.
- The chain works out the total on its own, while the agent calls `get_price` for each item. The printed steps show every call.
- Failed tests print the expected keyword and the actual reply, which helps when fixing the prompt.

## Notes

- Keyword tests are simple. A correct answer worded differently (like "five hundred") fails, so add alternatives with `|`.
- Prompts are LangChain templates, so no literal `{` or `}` in them.
- `create_agent` needs a recent `langchain` (1.x).
