# E-Commerce Discount Strategy — Monte Carlo Simulation

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AagyaAryal/E-Commerce-Discount-Strategy-Monte-Carlo-Simulation/blob/master/Monte_Carlo_Simulation_Evaluating_E_Commerce_Discount_Strategies_and_Profitability%20%282%29.ipynb)

## Project Overview

This project investigates the impact of different e-commerce discount strategies on business profitability using Monte Carlo simulation. It models uncertainty in customer purchasing behavior, order values, and product returns to evaluate whether offering higher discounts generates greater profitability.

The project combines statistical modeling, Python programming, and business analytics to support data-driven pricing decisions.

## Project Objectives

- Evaluate the profitability of four discount strategies: 0%, 10%, 20%, and 30%.
- Simulate customer purchasing behavior under uncertain market conditions.
- Analyze the relationship between discounts, purchase volume, and profitability.
- Quantify financial uncertainty using statistical measures and confidence intervals.
- Identify the most profitable discount strategy under the modeled assumptions.

## Technologies and Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- SciPy
- Statsmodels
- Jupyter Notebook

## Methodology

### 1. Simulation Design

The simulation models daily e-commerce operations using the following parameters:

| Parameter | Value |
|---|---:|
| Potential daily customers | 1,000 |
| Monte Carlo iterations | 10,000 per strategy |
| Discount strategies | 0%, 10%, 20%, 30% |
| Baseline average order value | $80 |
| Order value distribution | Log-normal |
| Product return probability | 26% |
| Product cost rate | 50% |
| Random seed | 2026 |

The simulation incorporates uncertainty in customer conversion, order values, product returns, and associated costs.

### 2. Monte Carlo Simulation

Each discount strategy is evaluated through 10,000 simulated business days to estimate expected profitability and financial variability.

The simulation accounts for:

- Customer purchase probability
- Random order values
- Discount-adjusted revenue
- Product costs
- Product returns
- Return handling costs
- Net daily profit

### 3. Statistical Analysis

The experimental results are evaluated using:

- Descriptive statistics
- Mean and standard deviation
- 95% confidence intervals
- Comparative analysis of discount strategies
- Profit distribution visualization
- Theoretical expected profit validation

## Experimental Results

| Discount | Mean Daily Profit | Profit Standard Deviation | Mean Daily Purchases |
|---|---:|---:|---:|
| 0% | $782.45 | $195.47 | 27.62 |
| 10% | $715.47 | $166.60 | 31.93 |
| 20% | $628.04 | $137.18 | 38.10 |
| 30% | $475.41 | $100.25 | 45.12 |

### 95% Confidence Intervals for Mean Profit

| Discount | Lower Bound | Upper Bound |
|---|---:|---:|
| 0% | $778.61 | $786.28 |
| 10% | $712.20 | $718.73 |
| 20% | $625.35 | $630.73 |
| 30% | $473.45 | $477.38 |

## Key Findings

- The 0% discount strategy achieved the highest expected daily profit under the modeled assumptions.
- Higher discounts increased customer purchase volume but reduced overall profitability.
- The 30% discount strategy generated approximately 63% more purchases than the no-discount strategy, while reducing expected profit by approximately 39%.
- Higher discounts reduced absolute profit variability but also reduced expected financial returns.
- Increased sales volume does not necessarily translate into increased profitability.

## Practical Business Applications

This project demonstrates how simulation-based analytics can help e-commerce businesses:

- Evaluate promotional strategies before implementation.
- Balance customer acquisition and profit margins.
- Estimate financial risks associated with discount campaigns.
- Understand the impact of product returns on profitability.
- Develop evidence-based pricing strategies.
- Reduce reliance on costly real-world promotional experiments.

## Model Validation and Reproducibility

A theoretical expected profit calculation is used to validate the simulated mean profit for each discount strategy.

A fixed random seed ensures reproducibility, while repeated simulation iterations provide stable estimates of expected financial outcomes.

## Limitations

- The simulation uses modeled customer behavior rather than actual transaction-level data.
- Purchase probabilities and return rates depend on selected assumptions and industry benchmarks.
- Customer retention, competitor pricing, seasonality, and long-term customer lifetime value are not explicitly modeled.
- The optimal discount strategy may change under different business conditions.

## Future Improvements

- Incorporate real-world e-commerce transaction data.
- Conduct sensitivity analysis across conversion rates, return rates, and operating costs.
- Model customer segmentation and purchasing preferences.
- Incorporate seasonal demand and competitor pricing.
- Extend the simulation to dynamic pricing and discount optimization.
- Develop an interactive dashboard for business decision-making.

## Skills Demonstrated

- Python Programming
- Monte Carlo Simulation
- Statistical Modeling
- Probability Distributions
- Statistical Inference
- Data Visualization
- Financial Risk Analysis
- Model Validation
- Business Analytics
- Data-Driven Decision-Making
- Reproducible Research

## Conclusion

The simulation demonstrates that aggressive discounting can increase purchase volume without necessarily improving profitability. Under the selected experimental conditions, the no-discount strategy generated the highest expected profit.

This project highlights the value of Monte Carlo simulation as a quantitative decision-support tool for evaluating business strategies under uncertainty.

## Author

**Agya Aryal**

Master of Science in Data Science and Analytics  
Kennesaw State University, Georgia, USA

Academic Project — STAT 7100: Statistical Methods  
Fall 2026
