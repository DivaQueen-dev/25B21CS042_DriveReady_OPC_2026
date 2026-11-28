# Day 2: Chatbot with memory, pricing and error handling

**Notebook:** `task.ipynb`

## What it does

**Part A: Sweet Crumbs chatbot**
- remembers earlier messages
- works out prices with a Python function
- logs each function call with a decorator
- replies in English or Telugu
- handles API errors without crashing

**Part B: BrightPage Stationery (homework)**
- classifies a message as `order`, `inquiry` or `complaint` (few-shot prompting)
- turns a free-text order into JSON

## How it works

- **Memory:** every request sends the system prompt plus the saved history. Only the last 6 exchanges are kept.
- **Pricing:** when a message has something like "2 chocolate cakes", the code calculates the total and gives it to the model as a note, so the price is always exact.
- **Errors:** if a call fails, the question is removed from the history and a friendly message is returned.
- **Classifier and JSON:** both use temperature 0. The classifier only accepts the three labels, and the JSON step returns `None` if the output isn't valid JSON.

## Run

```bash
pip install -r requirements.txt
cp .env.example .env      # add your Groq key
jupyter lab
```

Open `task.ipynb` and run it top to bottom. The last cell is a live chat.

## What to check

- After "my name is Ravi", the bot should answer "What was my name again?" correctly.
- "2 chocolate cakes and 3 cupcakes" should come out as Rs 1300 and Rs 180.
- The Telugu question should get a Telugu reply.
- With the internet off, you should get a friendly message and not a traceback.

## Notes

- Prices are sample values. Change `BAKERY_MENU` and `BRIGHTPAGE_CATALOG` to your own.
- Number words are understood up to ten ("two cakes"). Bigger ones in words are ignored.
- Groq has an OpenAI-compatible endpoint, so this day uses the `openai` library.
