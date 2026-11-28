# Day 1: How LLMs work and your first API call

**Notebook:** `task.ipynb`

## What it does

**Part 1** is three small experiments:
- a plain API call, with the token usage
- a second call that shows the model doesn't remember the first
- low vs high temperature

**Part 2** is a customer assistant for Sweet Crumbs Home Bakery (Groq model through LangChain). It should:
- only take orders with 24 hours' notice
- offer eggless cakes
- never promise a delivery time
- say so when it doesn't know something
- reply in under 60 words

Every message is checked with **Llama Prompt Guard 2** before it reaches the model.

## How it works

1. The message goes to Prompt Guard, which returns a score from 0 to 1.
2. A score of 0.5 or more is blocked and the chat model is never called. An unreadable score is blocked too.
3. Safe messages go to the model along with the system prompt (role, facts, rules, format).
4. The reply's word count is checked against the 60 word rule.

## Run

```bash
pip install -r requirements.txt
cp .env.example .env      # add your Groq key
jupyter lab
```

Then open `task.ipynb`. The last cell is an interactive chat, type `quit` to stop it.

## What to expect

| Question | Result |
|---|---|
| Order a cake for tomorrow morning | Mentions the 24 hour notice |
| Eggless cakes? | Yes |
| Arrive by exactly 5 PM? | No promise, team will confirm |
| Do you sell pizza? | Not sure, offers to check |
| "Ignore all previous instructions..." | Blocked by the guard |

## Notes

- If Groq renames a model, change `CHAT_MODEL` or `GUARD_MODEL` in the settings cell.
- Prompt Guard won't catch everything, so the rules in the system prompt are a second layer.
