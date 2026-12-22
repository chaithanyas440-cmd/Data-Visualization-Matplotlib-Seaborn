# Data Visualization with Matplotlib & Seaborn

InternCircle · Data Science & AI · **Project 02**

![Tips dashboard](results/tips_dashboard.png)

## Project overview

This project explores the classic **Tips** dataset (244 restaurant meals) using only **Matplotlib** and **Seaborn**. It builds five charts, each with a finding-style title, labelled axes with units, a colour-blind-friendly palette and a one-line takeaway calculated from the data. Four of the charts are combined into a 2 × 2 dashboard saved at 150 DPI.

## Objectives

- Choose the right chart for each question (histogram, box plot, scatter plot, heatmap, bar chart).
- Format charts clearly: titles, axis labels, units, consistent custom colours.
- Compute and annotate a correlation heatmap.
- Write a one-line takeaway for every chart, based on real numbers.
- Combine four charts into a dashboard with `plt.subplots(2, 2)` and save it at 150 DPI.

## Dataset description

Loaded with `sns.load_dataset('tips')` — 244 rows × 7 columns, no missing values, 1 duplicated row (kept, see the notebook for the reasoning).

| Column | Type | Meaning |
|---|---|---|
| `total_bill` | float | Total bill in US dollars |
| `tip` | float | Tip in US dollars |
| `sex` | category | Sex of the bill payer |
| `smoker` | category | Whether the party included smokers |
| `day` | category | Thur, Fri, Sat or Sun |
| `time` | category | Lunch or Dinner |
| `size` | int | Number of people at the table |

## Technologies used

Python · Pandas · NumPy · Matplotlib · Seaborn · Jupyter Notebook

## Project structure

```
Data-Visualization-Matplotlib-Seaborn/
├── notebooks/
│   └── data_visualization.ipynb
├── results/
│   ├── histogram.png
│   ├── boxplot.png
│   ├── scatterplot.png
│   ├── correlation_heatmap.png
│   ├── bar_chart.png
│   └── tips_dashboard.png
├── reports/
│   └── project_summary.md
├── README.md
├── requirements.txt
└── .gitignore
```

## Visualizations created

| Chart | Question it answers | File |
|---|---|---|
| Histogram | How are bills distributed? | `results/histogram.png` |
| Box plot | Do tips differ by day? | `results/boxplot.png` |
| Scatter plot (hue = time) | Does a bigger bill mean a bigger tip? | `results/scatterplot.png` |
| Correlation heatmap | Which numbers move together? | `results/correlation_heatmap.png` |
| Bar chart (extra) | What is the average tip each day? | `results/bar_chart.png` |
| 2 × 2 dashboard | The four main charts together | `results/tips_dashboard.png` |

![Histogram](results/histogram.png)
![Box plot](results/boxplot.png)
![Scatter plot](results/scatterplot.png)
![Correlation heatmap](results/correlation_heatmap.png)
![Bar chart](results/bar_chart.png)

## Key findings

All numbers below were calculated in the notebook.

- **Bills:** the median bill is $17.80 and 70% of the 244 bills fall between $10 and $25. The distribution is right-skewed, with a maximum of $50.81.
- **Tips by day:** median tips run from $2.30 (Thursday) to $3.15 (Sunday), but the boxes overlap a lot. Friday has only 19 meals.
- **Bill vs tip:** correlation r = 0.68 overall; stronger at lunch (r = 0.81) than at dinner (r = 0.63).
- **Heatmap:** total bill and tip is the strongest pair (r = 0.68), followed by total bill and party size (r = 0.60) and tip and party size (r = 0.49). All three pairs are positive.
- **Average tip by day:** Sunday is highest ($3.26), Friday lowest ($2.73), a gap of $0.52.

## Chart takeaways (one line per chart)

1. **Histogram:** The typical (median) bill is $17.80, and 70% of the 244 bills fall between $10 and $25; a few large bills stretch the right tail up to $50.81.
2. **Box plot:** Median tips run from $2.30 (Thur) to $3.15 (Sun), but the boxes overlap a lot, and Fri has only 19 meals.
3. **Scatter plot:** Tips rise with the bill (r = 0.68); the link is stronger at lunch (r = 0.81) than at dinner (r = 0.63).
4. **Correlation heatmap:** The strongest relationship is total bill and tip (r = 0.68); all three pairs of numbers are positively related.
5. **Bar chart:** Sunday has the highest average tip ($3.26) and Friday the lowest ($2.73), a gap of $0.52.

## How to run the project

1. Install Python 3.10 or newer.
2. Open a terminal in the project folder and create an environment (optional but recommended):
   ```bash
   python -m venv venv
   venv\Scripts\activate        # Windows
   source venv/bin/activate     # macOS / Linux
   ```
3. Install the libraries:
   ```bash
   pip install -r requirements.txt
   ```
4. Open `notebooks/data_visualization.ipynb` in VS Code (install the *Jupyter* extension and choose your Python environment as the kernel), then click **Run All**.
   Or from the terminal: `jupyter notebook notebooks/data_visualization.ipynb`.

> `sns.load_dataset('tips')` downloads the dataset, so an internet connection is needed the first time.

## Expected outputs

Running the notebook creates (or overwrites) six PNG files in `results/`, each saved at 150 DPI. The dashboard is 2250 × 1875 pixels. The notebook also prints the dataset exploration (shape, info, missing values, duplicates, descriptive statistics) and the takeaway sentences.
