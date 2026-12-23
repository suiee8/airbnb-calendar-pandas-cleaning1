# Airbnb Calendar Data Cleaning with Pandas

[Open in Google Colab](https://colab.research.google.com/github/suiee8/airbnb-calendar-pandas-cleaning1/blob/main/Airbnb_Calendar_Data_Cleaning.ipynb) · [Read the source data report](PROJECT_REPORT.md)

**Is January 50% or 67% available?** Two nights are available, one is unavailable and one has an unreadable flag. Counting all four treats the unknown night as booked. This notebook keeps all four rows and reports availability over the three known nights.

## Try it without a dataset

Open the notebook and choose **Runtime → Run all** in Colab. The default `USE_SAMPLE = True` runs eight fictional rows in memory and writes five CSVs under `output/sample/`. The final cell checks the results.

| Check | Expected result |
| --- | --- |
| Rows after removing a duplicate | 7 |
| Rows for review | 2, one bad date and one unknown availability flag |
| January availability | 2 of 3 known nights (66.67%) |
| February availability | 1 of 2 known nights (50%) |
| Price to investigate | $1,200 |

These figures describe the example only. A month with no known availability has a blank rate.

## Use your own dataset

Set `USE_SAMPLE = False` in the first code cell and rerun from the top. Real-data exports go directly under `output/`.

The source calendar CSV contains listing IDs, dates, availability, and prices. The original file is not included in this repository because it is a large local dataset. Download your permitted copy and place it at `data/calendar.csv`, or upload it when running the notebook in Google Colab.

Expected columns:
- `listing_id`
- `date`
- `available` (source values such as `t` / `f`)
- `price` (may be blank for unavailable dates)

## Run in Google Colab

Run the notebook. If prompted, upload `calendar.csv` from your computer (a ZIP containing the CSV is also supported).
The notebook creates an `output/` directory containing the cleaned data and quality-analysis CSVs.

## Run locally

```bash
python -m pip install -r requirements.txt
jupyter notebook Airbnb_Calendar_Data_Cleaning.ipynb
```

For your own data, place the CSV at `data/calendar.csv` before running.

## Cleaning and analysis steps

- Inspect shape, columns, types, and missing values.
- Standardize column names and remove exact duplicate rows.
- Parse dates, availability flags, and prices.
- Keep unavailable-date missing prices visible rather than assuming they are errors.
- Validate records and export rows requiring review.
- Add calendar features and summarize monthly availability.
- Flag potential price outliers using the IQR rule without automatically deleting them.
- Export cleaned data, quality summaries, review rows, and outlier candidates.

## Outputs

- `output/monthly_summary.csv`
- `output/cleaned_calendar.csv`
- `output/calendar_rows_for_review.csv`
- `output/data_quality_summary.csv`
- `output/potential_price_outliers.csv`

## Important note

Outlier flags are for investigation, not proof that a price is incorrect. Missing prices on unavailable dates may be expected in this dataset. Always review data-quality findings before using the data for decisions.

## License

Add a license if you want to specify reuse terms for this project.
