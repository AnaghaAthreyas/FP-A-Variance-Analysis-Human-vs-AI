# FP&A Variance Analysis: Human vs AI on Segment Results

An FP&A analysis of Costco's fiscal 2026 results by segment, plus a test of how well an AI assistant can draft the variance commentary. I rebuilt the segment numbers from Costco's filings, gave ChatGPT only the table, and checked every statement it wrote against the 10-K and the earnings release.

![Segment growth and margin change](fpa_segment_charts.png)

## What I found
ChatGPT got the numbers right. Where it fell short was the explanation.

| Result of my review (21 statements) | Count |
|---|---|
| Fully correct | 15 |
| Incomplete | 5 |
| Unsupported | 1 |
| Wrong | 0 |

What it missed:
1. **Gasoline prices.** It read ratio changes as cost pressure and efficiency. Costco's 10-K says the gross margin percentage fell 3 bps but rose 10 bps excluding gasoline price inflation, and SG&A fell 10 bps but rose 1 bp excluding it.
2. **Currency.** It called Canada and Other International growth strong without noting that reported comparable sales (7.8% and 9.8%) were well above the adjusted ones (6.7% and 6.5%), or that currency added $137 million to gross margin across the two segments.
3. **Context outside the table.** Membership fee growth, the 16-week fourth quarter and the one-time tariff refund benefit were not in its draft, and it could not have known them from the numbers alone.

## How it works
1. **Consolidation and tie-out.** The notebook loads Costco's reported figures for the United States, Canada, Other International and the total, and checks that they reconcile to reported operating income. If a check fails, the code stops.
2. **Variance analysis.** Year-over-year change in revenue and operating income, operating margin, and the change in merchandise costs and SG&A as a share of revenue, in basis points.
3. **AI draft.** ChatGPT received the variance table only, with web search off and no files. Its answer is saved word for word.
4. **Review.** Each statement is checked against the filings and marked correct, incomplete, unsupported or wrong, with the evidence noted.
5. **My commentary.** I wrote the corrected version and placed it next to the AI draft in an Excel report.

## Files
- `FPA_Variance_Analysis_Human_vs_AI.ipynb`: the notebook with all the steps and outputs
- `FPA_Variance_Analysis_Human_vs_AI.xlsx`: the report (variance table, AI draft next to my commentary, review log, and a record of the tool, date and prompt)
- `fpa_segment_charts.png`: the chart above

## How to run it
Open the notebook in Google Colab, click Runtime, then Run all. The last code cell creates the Excel file.

## Sources
All figures are in USD millions. Fiscal 2026 is the 52 weeks ended August 30, 2026.
- [Costco Form 10-K, fiscal 2026](https://www.sec.gov/Archives/edgar/data/909832/000090983226000093/cost-20260830.htm)
- [Costco fourth quarter and fiscal 2026 earnings release](https://investor.costco.com/news/news-details/2026/Costco-Wholesale-Corporation-Reports-Fourth-Quarter-and-Fiscal-Year-2026-Operating-Results/default.aspx)

## Limits
- This is an independent project built only from public filings. It is not affiliated with Costco and uses no internal data.
- Costco publishes no budget or guidance, so each segment is compared with the prior year.
- Some United States figures are derived (consolidated less Canada and Other International). The checks confirm they reproduce Costco's reported US operating income.
- Segment figures are in US dollars as reported, so they include gasoline price and currency effects.
- One company, one year, one prompt, one tool and one run. A different tool or prompt could do better or worse. This is a test, not a conclusion about AI.
- I used AI to help write the code in the notebook, separately from the AI draft being tested.

## Built with
pandas, matplotlib, openpyxl and Google Colab.
