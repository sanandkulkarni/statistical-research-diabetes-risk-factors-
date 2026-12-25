# Statistical Research: Diabetes Risk Factors in Excel

I carried out a statistical study of which patient characteristics are most closely linked to diabetes, using only Excel's built-in functions and the Analysis ToolPak. This repo has my raw data, my workbook, and an explanation of every sheet.

**How this README is organised**
- **Part 1: Theory** explains what each step does and why, in plain words.
- **Part 2: Numerical work** gives the formulas and results, sheet by sheet.

## What's in this repo

| File | What it is |
|---|---|
| `diabetes_raw.csv` | The raw dataset, exactly as I downloaded it. I never edited it. |
| `diabetes_analysis.xlsx` | My analysis workbook (7 sheets). |
| `README.md` | This file. |

## The data

I used the **Pima Indians Diabetes Database**, collected by the National Institute of Diabetes and Digestive and Kidney Diseases (NIDDK) and available on Kaggle (UCI Machine Learning): <https://www.kaggle.com/uciml/pima-indians-diabetes-database>. It was first used in Smith et al. (1988), *Using the ADAP learning algorithm to forecast the onset of diabetes mellitus*, Proceedings of the Symposium on Computer Applications in Medical Care.

I didn't collect this data. It has **768 patients** (all women aged 21 or older of Pima Indian heritage): **268 with diabetes** and **500 without**. Check the license on the Kaggle page before reusing it.

| Column | Meaning |
|---|---|
| Pregnancies | Number of pregnancies |
| Glucose | Plasma glucose after a 2-hour oral glucose tolerance test |
| BloodPressure | Diastolic blood pressure (mm Hg) |
| SkinThickness | Triceps skin fold thickness (mm) |
| Insulin | 2-hour serum insulin |
| BMI | Body mass index (kg/m²) |
| DiabetesPedigreeFunction | Family-history score |
| Age | Age in years |
| Outcome | 0 = no diabetes, 1 = diabetes |

---

# Part 1: Theory

## 1. Cleaning the data
Five columns contained zeros that are impossible: nobody has a glucose or BMI of 0. These zeros really mean "not recorded", so I treated them as missing values. I replaced each one with the **median** of the valid values in that column. I chose the median rather than the average because a few extreme values don't pull it around.

The catch is that this makes patients look more alike than they are. Insulin and skin thickness had the most gaps, so I trust results for those two the least.

## 2. Describing the two groups
Before testing anything, I looked at the average, middle value (median) and spread (standard deviation) of every factor, separately for people with and without diabetes. I also measured **skewness**, which shows whether a variable has a long tail of unusually high values. This matters because some tests work best on bell-shaped data.

## 3. How the tests work
Every test starts with a "no effect" assumption, called the **null hypothesis**: for example, "average glucose is the same in both groups". The test gives a **p-value**, the chance of seeing a result at least this extreme if the null hypothesis were true. If p is below 0.05, I treat the result as statistically significant and reject "no effect".

A p-value says whether an effect exists, not how big it is. That is why I paired the t-test with an effect size.

## 4. Welch's t-test
It compares the average of a factor between the two groups. I used Welch's version because it doesn't assume the groups have equal spread, which suits groups of different sizes (268 and 500).

## 5. Cohen's d (effect size)
With 768 patients, even tiny gaps come out significant. Cohen's d measures the gap in units of the typical spread, so I can tell whether it matters. Roughly, 0.2 is small, 0.5 medium and 0.8 large.

## 6. Correlation
It measures how closely a factor moves with the outcome, from −1 to +1. A value near 0 means little relationship, and a value near ±1 means a strong one. Because the outcome is just 0 or 1, this is a rough measure, but it is a useful way to rank the factors.

## 7. Chi-square test
Some questions are about categories, not averages: for example, "is diabetes more common in obese patients?" I grouped patients by BMI (normal or below, overweight, obese) and by age (21–30, 31–40, 41–50, 51+). The test compares the counts I actually saw with the counts I would expect if diabetes had nothing to do with the group. A big gap between the two gives a small p-value. For this test to be reliable, every expected count should be at least 5, which is why I merged the 4 underweight patients into the normal BMI group.

## 8. Multiple regression
Testing one factor at a time can mislead because factors overlap: older patients have often had more pregnancies and a higher BMI. Regression looks at all eight factors together and shows which ones still matter after the others are taken into account. **R²** tells me how much of the variation in diabetes status the model explains.

Because the outcome is yes/no, the proper method is logistic regression, which Excel doesn't have. I used linear regression instead, which is a simplification.

## 9. A word of caution
This analysis shows **association, not cause and effect**. It covers one population, and the data has gaps I had to fill in.

---

# Part 2: Numerical work, sheet by sheet

## Sheet 1: `Cleaned`
Zeros found and what I replaced them with (Find and Replace, with "Match entire cell contents" ticked):

| Column | Zeros found | Replaced with |
|---|---|---|
| Glucose | 5 | 117 |
| BloodPressure | 35 | 72 |
| SkinThickness | 227 | 29 |
| Insulin | 374 | 125 |
| BMI | 11 | 32.3 |

Median of the valid values: `=MEDIAN(IF(B2:B769<>0,B2:B769))`

Two columns I added:
- `BMI_Group` (J): `=IF(F2<=25,"Normal or below",IF(F2<=30,"Overweight","Obese"))`
- `Age_Group` (K): `=IF(H2<=30,"21-30",IF(H2<=40,"31-40",IF(H2<=50,"41-50","51+")))`

## Sheet 2: `Descriptive`
Formulas (shown for Pregnancies, where `0` means no diabetes and `1` means diabetes):
- Mean: `=AVERAGEIFS(Cleaned!A$2:A$769, Cleaned!$I$2:$I$769, 0)`
- Median: `=MEDIAN(IF(Cleaned!$I$2:$I$769=0, Cleaned!A$2:A$769))` (array formula)
- Standard deviation: `=STDEV.S(IF(Cleaned!$I$2:$I$769=0, Cleaned!A$2:A$769))` (array formula)
- Skewness: `=SKEW(Cleaned!A2:A769)`

| Variable | No diabetes: mean (SD) | Diabetes: mean (SD) | Skewness |
|---|---|---|---|
| Pregnancies | 3.30 (3.02) | 4.87 (3.74) | 0.90 |
| Glucose | 110.68 (24.71) | 142.13 (29.57) | 0.54 |
| BloodPressure | 70.92 (11.93) | 75.12 (11.95) | 0.14 |
| SkinThickness | 27.73 (8.55) | 31.69 (8.66) | 0.84 |
| Insulin | 127.79 (74.45) | 164.70 (100.93) | 3.38 |
| BMI | 30.89 (6.50) | 35.38 (6.60) | 0.60 |
| DiabetesPedigreeFunction | 0.43 (0.30) | 0.55 (0.37) | 1.92 |
| Age | 31.19 (11.67) | 37.07 (10.97) | 1.13 |

## Sheet 3: `T-tests`
Formulas (shown for Pregnancies):
- p-value: `=T.TEST(FILTER(Cleaned!A2:A769,Cleaned!I2:I769=1), FILTER(Cleaned!A2:A769,Cleaned!I2:I769=0), 2, 3)` (the `2` is two-tailed, the `3` is unequal variances; needs Excel 365/2021)
- Cohen's d: `=B2/SQRT(((268-1)*Descriptive!B7^2+(500-1)*Descriptive!B6^2)/(268+500-2))`

| Variable | Mean difference | p-value | Cohen's d | Effect |
|---|---|---|---|---|
| Pregnancies | 1.57 | 6.8 × 10⁻⁹ | 0.48 | Small |
| Glucose | 31.45 | 3.5 × 10⁻⁴¹ | 1.19 | Large |
| BloodPressure | 4.20 | 4.2 × 10⁻⁶ | 0.35 | Small |
| SkinThickness | 3.96 | 2.5 × 10⁻⁹ | 0.46 | Small |
| Insulin | 36.91 | 2.2 × 10⁻⁷ | 0.44 | Small |
| BMI | 4.50 | 2.6 × 10⁻¹⁸ | 0.69 | Medium |
| DiabetesPedigreeFunction | 0.12 | 6.1 × 10⁻⁶ | 0.37 | Small |
| Age | 5.88 | 1.2 × 10⁻¹¹ | 0.51 | Medium |

## Sheet 4: `Correlation`
Formulas (shown for Pregnancies):
- r: `=CORREL(Cleaned!A2:A769, Cleaned!I2:I769)`
- p-value: `=T.DIST.2T(ABS(B2*SQRT((768-2)/(1-B2^2))), 768-2)`

| Variable | r | p-value | Strength |
|---|---|---|---|
| Pregnancies | 0.222 | 5.1 × 10⁻¹⁰ | Weak |
| Glucose | 0.493 | 3.1 × 10⁻⁴⁸ | Moderate |
| BloodPressure | 0.166 | 3.9 × 10⁻⁶ | Weak |
| SkinThickness | 0.215 | 1.8 × 10⁻⁹ | Weak |
| Insulin | 0.204 | 1.2 × 10⁻⁸ | Weak |
| BMI | 0.312 | 8.3 × 10⁻¹⁹ | Moderate |
| DiabetesPedigreeFunction | 0.174 | 1.3 × 10⁻⁶ | Weak |
| Age | 0.238 | 2.2 × 10⁻¹¹ | Weak |

## Sheet 5: `Chi-square`
Formulas:
- Observed count: `=COUNTIFS(Cleaned!$J$2:$J$769, $A2, Cleaned!$I$2:$I$769, 0)`
- Diabetes rate: `=C2/(B2+C2)`
- Expected count: `=($B2+$C2)*SUM(B$2:B$4)/SUM($B$2:$C$4)`
- p-value: `=CHISQ.TEST(B2:C4, G2:H4)`
- Chi-square statistic: `=CHISQ.INV.RT(p, df)`

**BMI groups** (χ² = 73.06, df = 2, p = 1.4 × 10⁻¹⁶)

| BMI group | No diabetes | Diabetes | Rate |
|---|---|---|---|
| Normal or below (≤ 25) | 105 | 7 | 6.3% |
| Overweight (25–30) | 136 | 44 | 24.4% |
| Obese (> 30) | 259 | 217 | 45.6% |

**Age groups** (χ² = 73.81, df = 3, p = 6.5 × 10⁻¹⁶)

| Age group | No diabetes | Diabetes | Rate |
|---|---|---|---|
| 21–30 | 327 | 90 | 21.6% |
| 31–40 | 81 | 76 | 48.4% |
| 41–50 | 49 | 64 | 56.6% |
| 51+ | 43 | 38 | 46.9% |

## Sheet 6: `Regression`
Output of **Data Analysis ToolPak → Regression** (Y = Outcome, X = the 8 factors). These are pasted values, not live formulas, so re-run the ToolPak if the data changes.

Overall: R² = 0.321, adjusted R² = 0.314, F = 44.90, p = 4.3 × 10⁻⁵⁹, 768 observations.

| Predictor | Coefficient | p-value | Significant? |
|---|---|---|---|
| Intercept | −1.0237 | 1.4 × 10⁻²¹ | |
| Pregnancies | 0.0206 | 5.1 × 10⁻⁵ | Yes |
| Glucose | 0.0065 | 2.4 × 10⁻³⁰ | Yes |
| BloodPressure | −0.0012 | 0.356 | No |
| SkinThickness | 0.0002 | 0.922 | No |
| Insulin | −0.0002 | 0.396 | No |
| BMI | 0.0145 | 3.5 × 10⁻⁸ | Yes |
| DiabetesPedigreeFunction | 0.1306 | 0.003 | Yes |
| Age | 0.0021 | 0.176 | No |

## Sheet 7: `Summary`
Pulls the key numbers from the other sheets into one table: means for both groups, t-test p-value, Cohen's d, correlation, regression p-value, and the verdict `=IF(G2<0.05,"Yes","No")` for "Independent risk factor?" (Yes for Pregnancies, Glucose, BMI and DiabetesPedigreeFunction).

---

# Main takeaways
1. Glucose is the strongest factor, followed by BMI.
2. The diabetes rate climbs steeply with BMI (6% to 46%) and also changes with age.
3. Glucose, BMI, number of pregnancies and family history each matter independently. Together, all 8 factors explain about 32% of the variation in diabetes status.

# Things to keep in mind
- The data only covers Pima Indian women aged 21+, so the results may not apply to other groups.
- I filled missing values with medians, especially for insulin and skin thickness.
- Several variables are skewed, and Excel has no built-in Mann-Whitney or Shapiro-Wilk test, so I used Welch's t-test.
- Linear regression on a yes/no outcome is a simplification.
- This shows association, not cause and effect.

# Recreate it yourself
1. Download the dataset from Kaggle (link above). My copy is saved here as `diabetes_raw.csv`.
2. Open it in Excel and save a copy as `.xlsx`. Keep the original untouched.
3. Replace the impossible zeros with the medians in the table above.
4. Add the `BMI_Group` and `Age_Group` columns.
5. Build the sheets in the order listed.
6. Run the ToolPak regression and paste the output into `Regression`.

# Tools
Microsoft Excel (built-in functions and the Analysis ToolPak).
