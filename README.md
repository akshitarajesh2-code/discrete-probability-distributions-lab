# SDAV Lab

My lab programs for Statistics and Data Analysis/Visualization . Everything's written in Python and runs in Google Colab.

## 1. Probability & Bayes' Theorem
- Built sample spaces for coin tosses and dice rolls using `itertools.product`
- Calculated classical probabilities like getting 2 heads or rolling a sum of 7
- Verified the addition rule P(A∪B) = P(A) + P(B) − P(A∩B) and worked out conditional probability
- Applied Bayes' theorem to a medical test and a spam email classifier
- Simulated 10,000 coin tosses to see the Law of Large Numbers in action

## 2. Discrete Probability Distributions
- Modelled a Binomial distribution and found its mean, variance and skewness
- Used PMF and CDF to find probabilities like "exactly 7" or "at most 10" successes
- Compared theoretical and simulated means for Poisson distributions with different λ
- Worked with the Geometric distribution to find how many trials until the first success
- Plotted each distribution to see how its shape changes with its parameters

## 3. Continuous Probability Distributions
- Used the Normal distribution to work out the defect rate in shaft manufacturing
- Shaded the acceptable and defective regions on a bell curve
- Modelled time between cloud server requests with the Exponential distribution
- Showed the memoryless property of the Exponential distribution
- Demonstrated the Central Limit Theorem
  
  ## 4. Curve Fitting by Least Squares
- Derived and used the normal equations to fit a straight line
- Fitted quadratic, exponential and power curves (the last two by taking logs)
- Measured goodness of fit with R²
- Ran experiments changing noise, polynomial degree and exponents to see how the fit reacts
- Used a train/test split to spot underfitting and overfitting

## 5. Linear Regression – EV Range Prediction
- Predicted an electric vehicle's driving range from its battery charge
- Computed Pearson and Spearman correlation and interpreted the relationship
- Trained a Simple Linear Regression model with scikit-learn
- Found the slope and intercept and predicted the range at 75% charge
- Evaluated the model using MSE and R²

## 6. Sampling Distributions, Z-Test & Confidence Intervals
- Showed how the spread of sample means shrinks as sample size grows
- Compared theoretical and simulated standard error (σ/√n)
- Built 90%, 95% and 99% confidence intervals and compared their widths
- Ran a one-sample Z-test for a mean and a Z-test for a proportion
- Plotted the rejection region and the standard error curve
