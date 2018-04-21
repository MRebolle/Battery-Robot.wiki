Selection of the proper **statistical test** is of the essential importance for analysing retrieved data of an experiment.
Depending on the type of data points, different tests could more or less misleading or truthful.
Here is presented a division in the interest of making the selection process easier and accurate.

|                                                           |                                                                  | Type of Data                                                |                                              |                                               |
|:---------------------------------------------------------:|------------------------------------------------------------------|-------------------------------------------------------------|----------------------------------------------|-----------------------------------------------|
|                         _**Goal**_                        | **Measurement (from Gaussian Population)**                       | **Rank, Score, or Measurement (from Non- Gaussian Population)** | **Binomial,(Two Possible Outcomes)**             | **Survival Time**                                 |
|                   **Describe one group**                  | [mean](#mean), [sd](#standard-deviation)                                                         | [median](#median), [interquartile range](#interquartile-range)                                 | [proportion](#proportion)                                   | [Kaplan-Meier survival curve](#kaplan-meier-survival-curve)                   |
|       **Compare one group to a hypothetical value**       | [one-sample t-test](#one-sample-t-test)                                                 | [Wilcoxon test](#wilcoxon-test)                                               | [chi-square](#chi-square-test), or, [binomial test](#binomial-test) **               |                                               |
|              **Compare two unpaired groups**              | [unpaired t-test](#unpaired-t-test)                                                  | [Mann-Whitney test](#mann-whitney-test)                                           | [Fisher's test](#fisher's-test),([chi-square](#chi-square) for large samples) | [Log-rank test](#log-rank-test) or [Mantel-Haenszel](#mantel-haenszel)*             |
|               **Compare two paired groups**               | [paired t-test](#paired-t-test)                                                    | [Wilcoxon test](#wilcoxon-test)                                               | [McNemar's test](#mcnemar's-test)                               | [conditional proportional hazards regression](#conditional-proportional-hazards-regression)*  |
|         **Compare three or more unmatched groups**        | [one-way ANOVA](#one-way-anova)                                                    | [Kruskal-Wallis test](#kruskal-wallis-test)                                         | [Chi-square test](#chi-square-test)                              | [Cox proportional hazard regression](#cox-proportional-hazard-regression)**          |
|          **Compare three or more matched groups**         | [repeated-measures ANOVA](#repeated-measures-anova)                                          | [Friedman test](#friedman-test)                                               | [Cochrane Q](#cochrane-q)**                                 | [conditional proportional hazards regression](#conditional-proportional-hazards-regression)** |
|       **Quantify association between two variables**      | [Pearson correlation](#pearson-correlation)                                              | [Spearman correlation](#spearman-correlation)                                        | [contingency coefficients](#contingency-coefficients)**                   |                                               |
|      **Predict value from another measured variable**     | [simple linear regression](#simple-linear-regression), or, [nonlinear regression](#nonlinear-regression)               | [nonparametric regression](#nonparametric-regression)**                                  | [simple logistic regression](#simple-logistic-regression)*                  | [Cox proportional hazard regression](#cox-proportional-hazard-regression)*           |
| **Predict value from several measured or binomial variables** | [multiple linear regression](#multiple-linear-regression)*, or, [multiple nonlinear regression](#multiple-nonlinear-regression)** |                                                             | [multiple logistic regression](#multiple-logistic-regression)*                | [Cox proportional hazard regression](#cox-proportional-hazard-regression)*           |

# Statistical Tests
## One-way ANOVA
## Average value
### Mean
### Median
### Standard Deviation
## Kruskal-Wallis test
## One-sample t-test
## Pearson correlation
## Wilcoxon test
The **Wilcoxon test** is a non-parametric statistical test used to compare two related samples, matched samples, or repeated measurements on a single sample to assess whether their population mean ranks differ.

### Assumption
1. Data are paired and come from the same population.
1. Each pair is chosen randomly and independently.
1. The data are measured on at least an interval scale when, as is usual, within-pair differences are calculated to perform the test (though it does suffice that within-pair comparisons are on an ordinal scale).

### Implementations
* Implementation in [R](https://www.rdocumentation.org/packages/stats/versions/3.4.3/topics/wilcox.test): `wilcox.test(x,y, paired=TRUE)`
* Implementation in [Python](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.wilcoxon.html): `scipy.stats.wilcoxon(x, y=None, zero_method='wilcox', correction=False)`

[1] Table summary is extracted from https://www.graphpad.com/support/faqid/1790/
