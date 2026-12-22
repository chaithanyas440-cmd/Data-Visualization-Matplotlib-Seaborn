# Project Summary — Data Visualization with Matplotlib & Seaborn

## Introduction

This report summarises Project 02 of the InternCircle Data Science & AI internship. The aim was to turn a real dataset into clear, honest charts using Matplotlib and Seaborn, to write a one-line takeaway for each chart and to combine four charts into a 2 × 2 dashboard saved at 150 DPI. Everything below comes from running `notebooks/data_visualization.ipynb`.

## Dataset overview

The Tips dataset (`sns.load_dataset('tips')`) holds 244 restaurant meals with 7 columns: `total_bill`, `tip`, `sex`, `smoker`, `day`, `time` and `size`.

- **Quality checks:** no missing values; 1 duplicated row (two Thursday lunches for two people, each with a $13.00 bill and $2.00 tip). It was kept because identical round amounts can occur by chance, and removing 1 of 244 rows would not change the charts.
- **Types:** the four text columns are already categories; no conversion was needed.
- **Outliers:** kept, since they are real meals (for example the $10 tip on a Saturday).
- **Group sizes:** Dinner 176 meals, Lunch 68. By day: Saturday 87, Sunday 76, Thursday 62, Friday 19.
- **Descriptive statistics:** average bill $19.79 (median $17.80, range $3.07–$50.81); average tip $3.00 (range $1.00–$10.00); average party size 2.57 people.

## Visualizations performed

| # | Chart | Question | Seaborn function |
|---|---|---|---|
| 1 | Histogram | How are bills distributed? | `sns.histplot` |
| 2 | Box plot | Do tips differ by day? | `sns.boxplot` |
| 3 | Scatter plot (hue = time) | Does a bigger bill mean a bigger tip? | `sns.scatterplot` |
| 4 | Correlation heatmap | Which numbers move together? | `sns.heatmap` |
| 5 | Bar chart (extra) | What is the average tip each day? | `sns.barplot` |
| – | 2 × 2 dashboard (charts 1–4) | All four main views together | `plt.subplots(2, 2)` |

Formatting choices: a blue/orange colour-blind-friendly palette with no red/green pair, colour used only to carry meaning (orange = lunch, blue = dinner; dark blue highlights the best day), USD units on money axes, finding-style titles, the number of meals (n) shown under each day on the box plot, and a bar chart whose axis starts at zero.

## Important observations

1. **Bills are right-skewed.** Most meals are modest; a few large bills (up to $50.81) pull the average above the median.
2. **Tips vary more within a day than between days.** The box plots overlap heavily. The $10 tip, the largest in the data, occurred on a Saturday.
3. **Bigger bills come with bigger tips.** Overall r = 0.68. The relationship is stronger at lunch (r = 0.81) than at dinner (r = 0.63), but lunch has fewer meals (68 vs 176).
4. **All numeric columns are positively related.** Bill–tip r = 0.68, bill–party size r = 0.60, tip–party size r = 0.49.

## Key findings

- 70% of bills fall between $10 and $25; the median bill is $17.80.
- Median tips range from $2.30 (Thursday) to $3.15 (Sunday).
- Average tip by day: Thursday $2.77, Friday $2.73, Saturday $2.99, Sunday $3.26. Sunday is highest and Friday lowest, a gap of $0.52.
- Total bill and tip is the strongest correlation (r = 0.68).

## Written takeaways (one line per chart)

1. **Histogram:** The typical (median) bill is $17.80, and 70% of the 244 bills fall between $10 and $25; a few large bills stretch the right tail up to $50.81.
2. **Box plot:** Median tips run from $2.30 (Thur) to $3.15 (Sun), but the boxes overlap a lot, and Fri has only 19 meals.
3. **Scatter plot:** Tips rise with the bill (r = 0.68); the link is stronger at lunch (r = 0.81) than at dinner (r = 0.63).
4. **Correlation heatmap:** The strongest relationship is total bill and tip (r = 0.68); all three pairs of numbers are positively related.
5. **Bar chart:** Sunday has the highest average tip ($3.26) and Friday the lowest ($2.73), a gap of $0.52.

## Conclusion

In this dataset, **bill size is the clearest companion of tip size**, party size is related to both, and **the day of the week matters much less**: average tips differ by about half a dollar and the day-to-day boxes overlap heavily. Limits to keep in mind: only 244 meals from one waiter, Friday has few observations (19), the heatmap measures only straight-line relationships among three numeric columns, and correlation does not prove that one variable causes the other.

All six images are saved in `results/` at 150 DPI.
