# fakture
# Invoice Expiry Parser

A small learning project in Python. It reads fictional invoice lines from a
text file, extracts key fields with regular expressions, and shows which items
are expired or expiring soon.

> **Educational exercise only.** All data is fictional. This is not intended
> for real pharmacy use, clinical decisions, or any real patient or business data.

## What it does

For each line in `fakture.txt` the script extracts:

- product name
- lot (batch) number
- expiry date (month/year)
- quantity
- strength (mg)
- pack size

It then builds a table with `pandas`, calculates how many months remain until
expiry (based on today's date), and assigns a status:

- `istekao` (expired)
- `istice uskoro` (expires within 6 months)
- `u redu` (OK)
- `nema roka` (no expiry date found)

The result is also saved as `fakture_rokovi.csv`.

## Example input

```
Paracetamol 500mg x20 | LOT: A1234 | EXP:03/2027 | kol: 10
Amoksicilin 500mg x16 | LOT: F1111 | kol: 4
```

Lines with missing fields (for example no expiry date) are handled without
crashing; the missing value is marked as empty.

## How to run

1. Put `fakture.txt` in the same folder as `faktura_prototip.py`.
2. Install pandas: `pip install pandas`
3. Run: `python faktura_prototip.py`

It also runs in Google Colab: upload `fakture.txt`, then run the script.

## What I practised

- regular expressions (`re.findall`)
- functions and `return`
- handling missing data
- reading files
- building and filtering tables with `pandas`

## Limitations

- It only understands the simple, made-up line format used in `fakture.txt`.
- It does not read scanned or PDF invoices.
- It is a learning exercise, not a finished product.
