# Weather Data Visualizer

Early data-analysis repository containing a sample weather dataset (`Dataset.weather.txt`) and a Jupyter notebook (`Weather_analyser.ipynb`).

> **Accuracy note:** `Weather_analyser.ipynb` currently contains an Expense Tracker Plotly script referencing `D:\AI_PROJECTS\Expense Tracker\Expence_data.txt` (pie chart of `Category`/`Amount` and daily spending line chart), **not** weather-data visualization code for `Dataset.weather.txt`.

---

## Tech Stack

- **Language & Libraries:** Python, `pandas`, `plotly`, Jupyter Notebook

---

## Repository Layout

```text
Weather-Data-Visualizer/
├── Dataset.weather.txt    # Sample hand-made weather dataset (Date, Temperature, Condition; 5 data rows)
└── Weather_analyser.ipynb # Plotly visualization notebook (currently holds Expense Tracker code; see note above)
```

---

## How to Run

```bash
pip install pandas plotly jupyter
jupyter notebook Weather_analyser.ipynb
```

Before running, update the CSV input and output paths in `Weather_analyser.ipynb` to match `Dataset.weather.txt` (with weather columns `Date`, `Temperature`, `Condition`) or the intended expense dataset.
