# Day 5: RAG with ChromaDB, search tools and session memory

**Notebook:** `task.ipynb`

## What it does

The agent answers from a knowledge base and not from the prompt or the model's own memory.

- stores FAQ facts in ChromaDB and searches them by meaning
- wraps the search in a tool the agent can call
- keeps a separate chat history for each session
- runs tests from a CSV, one fresh session per test
- admits when the knowledge base has no answer
- **Homework:** the same thing for a coffee shop with 15 facts

The facts are in the notebook (12 for the bakery, 15 for the coffee shop), so there are no PDFs or data files to manage.

## Files

| File | Purpose |
|---|---|
| `task.ipynb` | Knowledge bases, search tool, agents, sessions, tests |
| `test.csv` | Bakery test questions with expected keywords (alternatives with `\|`) |

## Run

```bash
pip install -r requirements.txt
cp .env.example .env      # add your Groq key
jupyter lab
```

Open `task.ipynb`. The first run downloads Chroma's small embedding model, so it needs internet. The semantic search section works without an API key, the rest needs one.

## What to look for

1. **Semantic search:** "Can I pay using a phone app?" should find the UPI fact even though the words are different.
2. **Sessions:** after Ravi and Sravani introduce themselves, "What is my name?" should give each their own name.
3. **Tests:** every test has its own session, so the order of the questions doesn't matter.
4. **Unsupported questions:** "Do you sell pizza?" should get an "I'll check with the owner" answer, not an invention.
5. **Homework:** the coffee shop agent should remember that Meera is a student when she asks about discounts, and a new session shouldn't know her name.

## Notes

- Memory is a Python dictionary and the Chroma client is in memory, so both reset when the kernel restarts. `chromadb.PersistentClient(path=...)` keeps the knowledge base on disk.
- The search tool returns the top 2 facts with no similarity cutoff, so it's the prompt that stops the model from using an unrelated fact. A distance threshold would be a good next step.
- The Day 4 order tool is left out here to keep the focus on retrieval and memory.
- All facts, prices and policies are sample content.
