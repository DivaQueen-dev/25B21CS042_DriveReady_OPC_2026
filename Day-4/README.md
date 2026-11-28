# Day 4: Tool-calling agents, Pydantic and order logging

**Notebook:** `task.ipynb`

## What it does

**Sweet Crumbs agent** with three tools: `get_price`, `is_open` and `log_order`.

**BrightPage Stationery agent (homework)** with `quote_stationery` (10% off for 10+ of one item, free delivery above Rs 500, otherwise Rs 40) and `log_stationery_order`.

Also in the notebook:
- Pydantic models that check an order before it's saved
- reading an agent trace (human message, tool call, tool result, answer)
- a break-it test on tool names and docstrings
- edge cases that must not change the order file

## Run

```bash
pip install -r requirements.txt
cp .env.example .env      # add your Groq key
jupyter lab
```

Open `task.ipynb` and run it top to bottom. Saved orders go to `sweet_crumbs_orders.csv` and `brightpage_orders.csv`, created on first use (they're git-ignored).

## What to look for

1. **Trace:** a question about Sunday and prices should call both `is_open` and `get_price`.
2. **Break-it:** with a clear name and docstring the agent calls `get_price`. Renamed to `tool1` with the docstring "does stuff", it usually doesn't call it at all.
3. **Edge cases:** an item that isn't sold (donut), a missing date and a quantity of 0 should all get a helpful reply, and the row count before and after must be the same.
4. **Full order:** a complete request adds one row to the CSV.

## Saving to Google Sheets (optional)

Orders are always saved to the CSV. To also save them to a Google Sheet:

1. In Google Cloud, create a project, enable the **Google Sheets API** and create a **service account**. Download its JSON key and keep it outside the repo.
2. Create a Google Sheet and share it with the service account's email as an editor.
3. Copy the sheet ID from the URL (between `/d/` and `/edit`).
4. Put both in your `.env`:

```
GOOGLE_SHEET_ID=<sheet id>
GOOGLE_SERVICE_ACCOUNT_FILE=<path to the json key>
```

Each shop gets its own worksheet ("Sweet Crumbs Orders", "BrightPage Orders"), created on first use. If a Sheets call fails you'll see a warning and the order is still in the CSV. Don't commit the key or the sheet ID.

## Notes

- If the agent saves an order too early, make the wording in `BAKERY_PROMPT` stricter.
- Prices, hours, the discount and the delivery fee are sample values.
- Validation happens twice: first the tool's argument types, then the Pydantic model (for example quantity of at least 1).
