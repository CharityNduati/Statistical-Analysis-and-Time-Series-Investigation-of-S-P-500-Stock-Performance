## Statistical Analysis and Time-Series Investigation of S&P 500 Stock Performance (2014–2017)

**Author:** Charity Nduati
**Programme:** AnalystLab Africa – Experience Lab Internship Programme
**Track:** B – Data Science

> **Please note:** this project studies *historical* data (2 January 2014 to 29 December 2017). It does not describe today's market, it does not predict future returns, and it is not investment advice.

---

## 1. What this project is about

Financial analysts need clear evidence to compare stocks. Looking at raw prices is not enough, because a $1,000 stock is not automatically "better" than a $50 stock. This project uses statistics and time-series methods to compare the risk, return, trading volume and co-movement of seven large US stocks.

**Main research question:** *How did the risk and return of seven large US stocks differ between 2014 and 2017, and is there real statistical evidence that their daily returns (a) differ from zero, (b) are linked to trading volume, and (c) differ from each other?*

**Stocks studied (7):** AAPL, MSFT, AMZN, GOOGL, JPM, XOM, JNJ. All have a full record for all 1,007 trading days. They come from different sectors, so that the correlation results are fair and not only about big tech.

## 2. Files in this submission

| File | What it is |
|---|---|
| `Week6_SP500_Stock_Analysis_DataScience_Upgraded.ipynb` | The full analysis, already run, with all tables, charts and written explanations |
| `S&P 500 Stock Prices 2014-2017.csv` | The original dataset (never modified). Keep it in the same folder as the notebook |
| `README.md` | This file |

## 3. How to run it

1. Install Python 3.10 or newer.
2. Install the libraries:
   ```bash
   pip install pandas numpy scipy matplotlib seaborn statsmodels plotly jupyter
   ```
3. Put the CSV file in the same folder as the notebook.
4. Open the notebook and choose **Kernel → Restart & Run All**, or run it from the command line:
   ```bash
   jupyter nbconvert --to notebook --execute --inplace Week6_SP500_Stock_Analysis_DataScience_Upgraded.ipynb
   ```

The notebook uses a fixed random seed (42), so the results repeat.

## 4. How the notebook is organised (CRISP-DM)

1. **Setup** – libraries and small helper functions
2. **Phase 1: Business Understanding** – problem, users, decisions, research questions, success criteria
3. **Phase 2: Data Understanding** – full data-quality inspection
4. **Phase 3: Data Preparation** – sorting, new columns, stock selection
5. **Phase 4: Exploring the Data** – price charts, return distributions, unusual days
6. **Phase 5: Descriptive Statistics** – mean, median, min, max, standard deviation, variance, skew, kurtosis, normality tests
7. **Phase 6: Hypothesis Tests** – three hypotheses at the 5% level
8. **Phase 7: Time-Series Analysis** – rolling averages and volatility, stationarity, autocorrelation, decomposition
9. **Phase 8: Correlation Analysis** – Pearson and Spearman, rolling correlation, volatility correlation
10. **Robustness Check** – results re-tested after removing suspicious rows
11. **Phase 9: Evaluation and Limitations**
12. **Phase 10: Recommendations**

Every chart and test is followed by a short explanation in plain words.

## 5. Methods used

- **Data checks:** missing values, duplicates, zero volume, broken price rows, copied rows, very large one-day jumps, incomplete histories, sort order.
- **Returns:** daily percentage return `(today's close ÷ yesterday's close − 1) × 100`, calculated separately for each stock and only between consecutive trading days.
- **Hypothesis 1 (average return vs zero):** one-sample t-test and Wilcoxon signed-rank test.
- **Hypothesis 2 (volume and returns):** Spearman correlation (with Pearson shown) between *relative volume* and (a) the same-day return, (b) the size of the same-day move, (c) the next-day return.
- **Hypothesis 3 (do the stocks differ?):** Friedman test (main), Kruskal-Wallis, ANOVA, and the Levene and Fligner-Killeen tests for differences in spread. Pairwise follow-ups for all 21 pairs.
- **Multiple testing:** Holm correction applied to every group of tests.
- **Time series:** moving averages, rolling volatility, Augmented Dickey-Fuller test, ACF and Ljung-Box test, additive decomposition of log price, and a 500-shuffle benchmark to check whether any seasonality is real.
- **Correlation:** Pearson and Spearman on returns, a demonstration of why price levels must not be correlated, 60-day rolling correlations, and volatility correlations.
- **Hand checks:** the return formula, the 20-day moving average and the 20-day rolling volatility were each recomputed by hand and matched exactly.

## 6. Main results

| Question | Answer |
|---|---|
| Highest and lowest closing prices in the dataset | Highest: PCLN, $2,049.00 on 2017-08-08. Lowest: CHK, $1.59 on 2016-02-12 |
| Highest return and highest risk | AMZN: average daily return 0.124% and volatility 1.86% a day. JNJ was the calmest (0.89% a day). XOM was slightly negative on average |
| Is any average daily return different from zero? | **No**, after the Holm correction (smallest corrected t-test p-value is 0.23). MSFT and AMZN look significant only before the correction |
| Volume and returns | Strong link with the **size** of the move (Spearman 0.35 to 0.46 in all seven stocks). **No** link with the direction of the move or with the next day's return |
| Do the stocks differ? | Mainly in **risk**: 15 of 21 pairs differ in spread. Average returns are hard to tell apart (none of the 21 pairs differs after correction) |
| Are prices steady over time? | No. Prices wander. Daily returns are steady |
| Do returns have memory? | Almost none. Wild days do come in groups for JPM, XOM and JNJ |
| Is there seasonality? | No evidence of real seasonality in any stock, at 21-day or 252-day cycles |
| Do the stocks move together? | Yes, a little. Pearson 0.23 to 0.57. Strongest inside tech. The relationships change a lot over time |
| Do the findings depend on suspicious rows? | No. Removing 19 returns changed almost nothing |

## 7. Data problems found

Besides the figures in the assignment (11 missing opens, 8 missing highs, 8 missing lows, 4 zero-volume rows, 26 incomplete histories, no duplicate symbol-date rows), the notebook found:

- The file is sorted by date first, not by symbol first, so it must be re-sorted before any return is calculated.
- **12 rows break basic price logic** (for example an open far outside the day's high and low).
- **2,250 rows (0.45%) copy the open, high and low of another date** for the same stock, clustered on a few dates such as 2017-08-01.
- **87 daily moves above 20%**, several of which look like unadjusted spin-offs or share splits. LNT looks like a one-day bad price (−49% then +101%).
- The file mixes adjusted and unadjusted price series and has no adjusted-close column.

## 8. Assumptions and limitations

- Currency is assumed to be US dollars (the file has no currency column).
- Sector names are general knowledge, not dataset fields.
- Returns come from price only (no dividends). Long-term price changes are not adjusted for corporate actions.
- Seven stocks over one four-year period. The results are not claims about all 505 symbols, and it was not checked which companies were in the S&P 500 at which time.
- Daily returns have fat tails and volatility comes in groups, so the tests are only approximately right. Correlation does not mean causation.
- Historical performance does not guarantee future returns.

## 9. Tools used

Python, pandas, NumPy, SciPy, Matplotlib, Seaborn, Statsmodels and Plotly.

**Note on Statsmodels and Plotly:** when the saved results in the notebook were produced, Statsmodels and Plotly were not installed. The notebook detects this and uses its own helper functions for the ADF test, ACF, Ljung-Box test and decomposition (the ADF table then shows the test statistic against the 5% critical value, without a p-value). If you install both libraries and re-run, the notebook uses them automatically and also produces the interactive Plotly charts. I recommend running it once this way before submitting.

**Attribution:** the dataset was supplied by AnalystLab Africa. The analysis was developed with the help of Claude (Anthropic) as an assistant tool, and the results and commentary were reviewed by the author.

## 10. Author

**Charity Nduati**
Data Science Track – AnalystLab Africa Experience Lab Internship Programme

