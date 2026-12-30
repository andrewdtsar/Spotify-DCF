# Spotify DCF Model and Stock Pitch

**[Try the live model](https://portfolio-lilac-eight-29.vercel.app/projects/spotify-dcf)**: change the growth, margins or share price and watch the rating move. Nothing you change is saved.

**Question:** is one share of Spotify (NYSE: SPOT) worth its price?

**Answer on December 28, 2026:** HOLD for 12 months, with a $570 price target against a $619.51 share price. I would buy at $495 or lower and sell at $635 or higher.

![Summary tab of the Excel model](images/summary-tab.png)

## How the target is built

| Method | Value per share in 12 months | Weight |
|---|---|---|
| Ten-year DCF | $620 | 75% |
| Ten comparable companies | $422 | 25% |
| **Price target, rounded to the nearest $5** | **$570** | |

| Case | Revenue growth a year to 2030 | 2030 operating margin | DCF value in 12 months |
|---|---|---|---|
| Bear | 8.5% | 17.8% | $417 |
| Base | 12.8% | 20.7% | $620 |
| Bull | 15.8% | 24.2% | $860 |

## Files

| File | What it is |
|---|---|
| [Spotify-DCF-Model.xlsx](Spotify-DCF-Model.xlsx) | The full model: three linked statements, DCF, discount rate, scenarios, sensitivity tables, comparable companies and 1,000 simulated futures |
| [Spotify-Stock-Pitch.pptx](Spotify-Stock-Pitch.pptx) | The ten-slide pitch |

To use the Excel file, open it on GitHub and click the download button. Yellow cells are inputs, and everything else recalculates. Your copy is yours to change. The original here stays the same.

## Where it could be wrong

- **Most of the value is far away.** 62% of the business value comes from after 2036.
- **The discount rate is a judgement.** I use 9.3%. One point higher cuts today's value from $568 to $493. With the published beta of 1.44 and only the US bond yield, it falls to $417.
- **The last quarter of 2026 is an estimate.** Results are expected in February 2027.
- **No company is a perfect match.** Apple, Amazon and YouTube sell music inside much larger businesses.

## The pitch

![All ten slides](images/pitch-slides.png)

## Sources

Spotify filings and shareholder decks to Q3 2026, the Federal Reserve (FRED), Aswath Damodaran (NYU Stern), stockanalysis.com, IFPI and MIDiA Research. The Guide tab in the Excel file lists each one.

Student project for learning, not investment advice. Prices do not update. Built with help from Claude (AI).
