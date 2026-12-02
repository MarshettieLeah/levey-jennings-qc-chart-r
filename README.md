# Levey-Jennings QC Chart with Westgard Rules (R)

An R project that builds a Levey-Jennings quality control chart and automatically
flags Westgard rule violations in laboratory QC data.

**Note:** This project uses **simulated data only**. It contains no patient information.

![Levey-Jennings chart](levey_jennings_R.png)

## What it does
- Reads daily QC results (date, value) from a CSV file
- Calculates z-scores from the established mean and SD
- Checks five Westgard rules: 1-3s, 2-2s, R-4s, 4-1s and 10x
- Draws the chart with ±1, ±2 and ±3 SD limits, and circles violations
- Saves the chart (PNG) and a table of violations (CSV)

## Westgard rules checked
| Rule | Meaning | Typical cause |
|---|---|---|
| 1-3s | One result beyond ±3 SD | Random error |
| 2-2s | Two consecutive results beyond 2 SD, same side | Systematic error |
| R-4s | Two consecutive results more than 4 SD apart | Random error |
| 4-1s | Four consecutive results beyond 1 SD, same side | Drift or shift |
| 10x | Ten consecutive results on one side of the mean | Shift |

## How to run it
1. Install R and RStudio.
2. Install the tidyverse package: `install.packages("tidyverse")`
3. Download `lj_chart.R` and `my_qc.csv` into the same folder.
4. Open `lj_chart.R` in RStudio and press **Ctrl + Shift + Enter**.

To use your own data, replace `my_qc.csv` with a CSV that has columns `date`
and `value`, then set `target_mean` and `target_sd` at the top of the script.

## Skills shown
R (tidyverse, ggplot2), data cleaning, quality control, Westgard rules,
data visualisation.

## Author
Masheti Leah Achitsa, Medical Laboratory Scientist, Nairobi, Kenya
marshettieleah@gmail.com
