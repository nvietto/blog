
---
title: ""
subtitle: 
excerpt: " "
date: 
author: "Nicholas Vietto"
draft: false
layout: single
---



Regression assumptions
 · MD
Title

The Five Assumptions Behind Every Regression (and How to Check Them)
Subtitle

What your regression output isn't telling you
Excerpt

Regression software will always hand you coefficients and p-values. Whether you should trust them depends on five assumptions. Here's what they are, why they matter, and how to check them.
Date

2026-12-11
Author

Nicholas Vietto
Draft

false
Layout

single
Tags

statistics, regression, OLS, research methods












## 
From dissertation cut secion 

Regression models are used widely across fields such as social sciences, psychology, and economics, where research often relies on observational data and experimental manipulation is not possible in the same way it is in disciplines such as biology.

However, for regression results to be valid and the resulting conclusions trustworthy, several key model assumptions must be satisfied (Gelman et al., 2021; Gujarati & Porter, 2009). 

Here we will go over those assumpptions 


The first assumption is linearity, which states that the regression model must be linear in the parameters.
In other words, the regression coefficients combine additively to form a linear expression that describes the conditional mean of the dependent variables as a function of its predictors. 
When the true relationship between predictors and the dependent variable is non-linear, and the model does not account for this (e.g., via quadratic or other functional transformations), the model becomes misspecified, leading to biased estimates of the modeled effects. 
The linearity assumption is commonly evaluated with a residual - verses - fitted values plots, where curvature in the residuals indicates the misspecification of the model’s functional form. 
Figure (ADD) illustrates this diagnostic, showing a case where linearity is satisfied (left) and a case where the true relationship is non-linear (quadratic) and the fitted linear model is misspecified (right). 



The second assumption is independence of errors, which requires that the error terms associated with each observation be independent of the errors from all other observations.
Violations of the independence of errors assumption commonly arise in longitudinal or clustered data where observations are grouped, or the same individual is measured repeatedly across time. 
When errors are not independent (i.e., correlated), standard errors become biased. For example, students clustered into the same classroom may share unobserved characteristics (e.g., teacher quality, classroom environment). 
When the unobserved characteristics are omitted from the model, their influence gets absorbed into the error term, leading to correlated errors within the model. 
When errors become correlated, the metrics for statistical inference (e.g., standard error, confidence intervals, p-values) become biased, leading to misleading conclusions.

The third assumption is homoskedasticity, which requires that the variance (spread) of the error terms remain constant across all levels of the independent variables. 
In other words, the unexplained variation around the regression line is constant across observations - no group(s) of observations contributes disproportionately to the uncertainty in the model.
When homoskedasticity is violated, the dispersion of the residuals varies systematically as a function of the predictors or fitted values - a condition called heteroskedasticity. 
Heteroskedasticity leads to biased standard errors, which distort metrics of statistical inference such as p-values and confidence intervals.
For example, in a model predicting income from education, unexplained variation in income may be larger among individuals with higher levels of education, due to greater education attainment opening access to a wider range of income trajectories and increase the influence of unobserved factors. 
This presents a pattern that commonly appears as a funnel-shaped structure in a residual-verses-fitted plot, where the spread of the residuals widens or narrows across fitted values, indicating that unexplained variance is not constant across observations.
Figure X illustrates this diagnostic, with a relatively uniform spread of residuals indicating homoskedasticity (left), and a funnel-shaped widening of residuals when the assumption is violated and heteroskedasticity is present (right). 



The fourth assumption is the absence of perfect multicollinearity, which requires that no independent variable be an exact linear combination of another. 
In other words, the independent variables must not be perfectly correlated, as this makes the regression model unidentifiable and prevents estimation of the coefficients because the model cannot distinguish one unique contribution from another.
When predictors are highly correlated the model remains identifiable, however, the standard errors become inflated due to insufficient information to separate correlated predictors, producing unstable estimates and obscuring interpretations of the individual predictors. 

Finally, the assumption of normality of residuals requires that the residuals from the fitted regression model follow a normal (Gaussian) distribution with a mean of zero - reflecting symmetric and healthy random variation around the estimated conditional mean. 
When this assumption is violated, such as through the presence of skewness (an asymmetrical distribution), heavy tails (excess of extreme values), or influential observations (outliers), standard errors, confidence intervals, and p-values may become unreliable.
Accordingly, normality of residuals is commonly assessed using a quantile-quantile (Q-Q) plot, where deviations from the reference line indicate a violation in normality. 
Figure X illustrates this diagnostic, showing normal distributed residuals (left) and residuals with heavy tail deviations (right), indicating a violation in normality. 


	Taken together, these assumptions are the foundation for the OLS model. When they are fully satisfied, OLS provides unbiased estimates and supports valid statistical inference.
	Although, if one or more of the assumptions are violated or ignored, the reliability of the model’s estimates and associated inferences become compromised (Berk, 2018; Erceg-Hurn & Mirosevich, 2008; Micceri, 1989). 
	The next section introduces modern extensions of the classical regression framework discussed above, namely GLMs, which expand the flexibility of OLS by accommodating non-normal distributed dependent variables.  
