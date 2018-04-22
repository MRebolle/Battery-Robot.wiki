Selection of the proper **statistical test** is of the essential importance for analysing retrieved data of an experiment.
Depending on the type of data points, different tests could more or less misleading or truthful.
Here is presented a division in the interest of making the selection process easier and accurate.

|                                                           |                                                                  | Type of Data                                                |                                              |                                               |
|:---------------------------------------------------------:|------------------------------------------------------------------|-------------------------------------------------------------|----------------------------------------------|-----------------------------------------------|
|                         _**Goal**_                        | **Measurement (from Gaussian Population)**                       | **Rank, Score, or Measurement (from Non- Gaussian Population)** | **Binomial,(Two Possible Outcomes)**             | **Survival Time**                                 |
|                   **Describe one group**                  | [mean](#mean), [sd](#standard-deviation)                                                         | [median](#median), [interquartile range](#interquartile-range)                                 | [proportion](#proportion)                                   | [Kaplan-Meier survival curve](#kaplan-meier-estimator)                   |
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
The **mean** and _expected value_ are used synonymously to refer to one measure of the central tendency either of a probability distribution or of the random variable characterized by that distribution.
* Implementation in [R](https://www.r-bloggers.com/r-tutorial-series-summary-and-descriptive-statistics/): `mean(x)`
* Implementation in [Python](https://docs.scipy.org/doc/numpy/reference/generated/numpy.mean.html): `numpy.mean(a, axis=None, dtype=None, out=None, keepdims=<class 'numpy._globals._NoValue'>)`

### Median
The **median** is the value separating the higher half of a data sample, a population, or a probability distribution, from the lower half.
* Implementation in [R](https://www.r-bloggers.com/mean-and-median/): `median(x)`
* Implementation in [Python](https://docs.scipy.org/doc/numpy/reference/generated/numpy.median.html): `numpy.median(a, axis=None, out=None, overwrite_input=False, keepdims=False)`

### Standard Deviation
The **standard deviation** is a statistical method that is used to quantify the amount of variation or dispersion of a set of data values.
* Implementation in [R](https://www.r-bloggers.com/standard-deviation-vs-standard-error/): `sd(x)`
* Implementation in [Python](https://docs.scipy.org/doc/numpy/reference/generated/numpy.std.html): `numpy.std(a, axis=None, dtype=None, out=None, ddof=0, keepdims=<class 'numpy._globals._NoValue'>)`

## Kaplan-Meier estimator
The **Kaplan–Meier estimator** is a non-parametric statistical method used to estimate the survival function from lifetime data.
### Assumptions
1. The event status should consist of two mutually exclusive and collectively exhaustive states: "censored" or "event".
1. The time to an event or censorship (known as the "survival time") should be clearly defined and precisely measured.
1. Where possible, left-censoring should be minimized or avoided.
1. There should be independence of censoring and the event.
1. There should be no secular trends (also known as secular changes).
1. There should be a similar amount and pattern of censorship per group.
### Implementations
* Implementation in [R](https://www.r-bloggers.com/survival-analysis-with-r/): `survfit(y_bmt ~ 1)`
* Implementation in [Python](http://lifelines.readthedocs.io/en/latest/Quickstart.html#kaplan-meier-and-nelson-aalen): `kmf.fit(T, event_observed=E)`

## Kolmogorov-Smirnov test
The **Kolmogorov–Smirnov test** is a nonparametric statistical method of the equality of continuous, one-dimensional probability distributions that can be used to compare a sample with a reference probability distribution, or to compare two samples. 
### Assumptions
1. The sample is a random sample
1. The theoretical distribution must be fully specified.
1. The theoretical distribution is assumed to be continuous.
1. The sample distribution is assumed to have no ties.
### Implementations
* Implementation in [R](https://www.r-bloggers.com/goodness-of-fit-test-in-r/): `ks.test(x, y)`
* Implementation in [Python](https://docs.scipy.org/doc/scipy-0.14.0/reference/generated/scipy.stats.kstest.html): `scipy.stats.kstest(rvs, cdf, args=(), N=20, alternative='two-sided', mode='approx')`

## Kruskal-Wallis test
The *Kruskal-Wallis test** is a non-parametric statistical method for testing whether samples originate from the same distribution.
### Assumptions
1. The samples drawn from the population are random.
1. The observations are independent of each other.
1. The measurement scale for the dependent variable should be at least ordinal.
### Implementations
* Implementation in [R](https://www.r-bloggers.com/kruskal-wallis-one-way-analysis-of-variance/): `kruskal.test(list(g1=a, g2=b, g3=c, g4=d))`
* Implementation in [Python](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.kruskal.html): `scipy.stats.kruskal(*args, **kwargs)`

## Pearson correlation
The **Pearson correlation** is a statistical method used for testing the linear correlation between two variables X and Y. 
### Assumptions
1. The data sets to be correlated should approximate the normal distribution.
1. If the points lie equally on both sides of the line of best fit, then the data is homoscedastic.
1. The data follows a linear relationship.
1. The data is continuous.
1. Data are paired and come from the same population.
1. No outliers must be present in the data.
### Implementations
* Implementation in [R](https://www.r-bloggers.com/correlation-and-linear-regression/): `cor(df,method="pearson")`
* Implementation in [Python](https://docs.scipy.org/doc/scipy-0.14.0/reference/generated/scipy.stats.pearsonr.html): `scipy.stats.pearsonr(x, y)`

## Spearman correlation
The **Spearman correlation** is a nonparametric statistical method used for testing the rank correlation (statistical dependence between the rankings of two variables).
### Assumptions
1. The data sets to be correlated should approximate the normal distribution.
1. If the points lie equally on both sides of the line of best fit, then the data is homoscedastic.
1. The data follows a linear relationship.
1. The data is continuous.
1. Data are paired and come from the same population.
1. No outliers must be present in the data.
### Implementations
* Implementation in [R](https://www.r-bloggers.com/correlation-and-linear-regression/): `cor(df,method="spearman")`
* Implementation in [Python](https://docs.scipy.org/doc/scipy-0.14.0/reference/generated/scipy.stats.spearmanr.html): `scipy.stats.spearmanr(a, b=None, axis=0)`

## One-sample t-test
The **one-sample t-test** is a statistical method used for testing the null hypothesis that the population mean is equal to a specified value `mu_0`.
### Assumptions
1. The dependent variable must be continuous (interval/ratio).
1. The observations are independent of one another.
1. The dependent variable should be approximately normally distributed.
1. The dependent variable should not contain any outliers.
### Implementations
* Implementation in [R](https://www.r-bloggers.com/one-sample-students-t-test/): `t.test(a, mu=mu_0)`
* Implementation in [Python](https://docs.scipy.org/doc/scipy-0.14.0/reference/generated/scipy.stats.ttest_1samp.html): `scipy.stats.ttest_1samp(a, popmean, axis=0)`

## Two-sample t-test
The **one-sample t-test** is a statistical method used for testing the null hypothesis such that the means of two populations are equal.
### Assumptions
1. The populations from which the samples have been drawn should be normal - appropriate statistical methods exist for testing this assumption (e.g. the [Kolmogorov Smirnov non-parametric test](#kolmogorov-smirnov-test)).
1. The standard deviation of the populations is unknown. This assumption can be tested by the F-test.
1. Samples have to be randomly drawn independent of each other.
### Implementations
* Implementation in [R](https://www.r-bloggers.com/two-sample-students-t-test-1/): `t.test(a,b, var.equal=TRUE, paired=FALSE)`
* Implementation in [Python](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ttest_ind.html): `scipy.stats.ttest_ind(a, b, axis=0, equal_var=True, nan_policy='propagate')`

## Paired t-test
The **paired t-test** is a statistical method used for testing the null hypothesis that the difference between two responses measured on the same statistical unit has a mean value of zero.
The dependent variable must be continuous (interval/ratio).
### Assumptions
1. The observations are independent of one another.
1. The dependent variable should be approximately normally distributed.
1. The dependent variable should not contain any outliers.
### Implementations
* Implementation in [R](https://www.r-bloggers.com/paired-students-t-test/): `t.test(a,b, paired=TRUE)`
* Implementation in [Python](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ttest_rel.html): `scipy.stats.ttest_rel(a, b, axis=0, nan_policy='propagate')`

## Unpaired t-test
The **paired t-test** is a statistical method used for testing whether the slope of a regression line differs significantly from 0.
### Assumptions
1. The observations are independent of one another.
1. The dependent variable should be approximately normally distributed.
1. The dependent variable should not contain any outliers.
1. The data is continuous.
1. The groups should have equal variance.
### Implementations
* Implementation in [R](https://www.r-bloggers.com/paired-students-t-test/): `t.test(x, y, alternative="two.sided", var.equal=FALSE)`
* Implementation in [Python](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ttest_ind.html): `scipy.stats.ttest_ind(a, b, axis=0, equal_var=True, nan_policy='propagate')`

## Wilcoxon test
The **Wilcoxon test** is a non-parametric statistical method used to compare two related samples, matched samples, or repeated measurements on a single sample to assess whether their population mean ranks differ.
### Assumptions
1. Data are paired and come from the same population.
1. Each pair is chosen randomly and independently.
1. The data are measured on at least an interval scale when, as is usual, within-pair differences are calculated to perform the test (though it does suffice that within-pair comparisons are on an ordinal scale).
### Implementations
* Implementation in [R](https://www.r-bloggers.com/wilcoxon-signed-rank-test/): `wilcox.test(a,b, paired=TRUE)`
* Implementation in [Python](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.wilcoxon.html): `scipy.stats.wilcoxon(x, y=None, zero_method='wilcox', correction=False)`

[1] Table summary is extracted from https://www.graphpad.com/support/faqid/1790/
