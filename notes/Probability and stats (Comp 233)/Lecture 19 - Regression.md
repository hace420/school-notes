- Correlation asks whether variables are related. 
- Regression asks whether one variable can predict another

# Dependent and Independent Variables

*→ In many situations, there is a single response variable Y, also called the dependent variable, which depends on the value of a set of input, also called independent, variables*

- x = input (independent variable). 
- Y = response (dependent variable). 
- Goal: model Y as a function of x.

# Simple Linear Regression Model

**Y = α + βx + e. α =intercept, β=slope, e=random error (assumed to be a random variable having mean 0). 

*→  β>0 positive relationship. β<0 negative relationship. β=0 no linear relationship.*

## Multi-Variate Linear Relationships

![[Pasted image 20261201102514.png]]

# Least Squares Estimators of the Regression Parameters

![[Pasted image 20261201103025.png]]

>NOTE: ^ on top of Y means predicted value.(called y hat)

*→ If A is the point estimator of α and B of β, then the point estimator of the response corresponding to the input variable $x_i$ would be A + B$x_i$ .*

![[Pasted image 20261201103358.png]]

→ So the least squares point estimators of β and α corresponding to the data set $x_i$ , $Y_i$ , i = 1, …, n are, respectively,

![[Pasted image 20261201103718.png]]![[Pasted image 20261201103726.png]]

# Variance of Responses

![[Pasted image 20261201104806.png]]
![[Pasted image 20261201104818.png]]

# Proposition

*→ Suppose that the responses $Y_i$ , i = 1, … , n, are independent normal random variables with means " $\alpha$ + $\beta xi$ and common variance $\sigma^2$*
![[Pasted image 20261201105503.png]]

# Statistical Inferences concerning β

## Hypothesis on β

![[Pasted image 20261201110820.png]]

we use the following (note that $\sigma^2$ has been replaced by $SS_r$/(n − 2)):

![[Pasted image 20261201110900.png]]

## Test Statistic for β tests

-  If we assume $\beta$ = $\beta_0$ we can define the following test statistic:

![[Pasted image 20261201111031.png]]

## Hypothesis Test of $H_0$ : β = 0

![[Pasted image 20261201111234.png]]

>NOTE : in this case $\gamma$ is the same as $\alpha$ in previous slides just dont want to use it here as $\alpha$ is used elsewhere but means the same thing 
## Confidence Interval Estimate of β

- From the previous hypothesis test, we can easily define a confidence interval estimate for β . 
- With 100(1 − $\gamma$)) percent confidence, β will lie within

![[Pasted image 20261201111432.png]]