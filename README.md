# Forecasting Popular-Vote Share with ANES: A Postdictive Prediction Practice

*Madeleine MacWilliamson · Master's in Computational Social Science · CSS 211 Statistical Methods*

A replication, critique, and extension of Camatarri (2025), [*"Predicting Popular-vote Shares in US Presidential Elections: A Model-based Strategy Relying on ANES Data."*]([url](https://www.cambridge.org/core/journals/ps-political-science-and-politics/article/predicting-popularvote-shares-in-us-presidential-elections-a-modelbased-strategy-relying-on-anes-data/CC6B59BAC456CAC43C96F27FBAAF2290#supplementary-materials))

## Overview

Camatarri (2025) claims that his Bayesian model built on ANES pre-election survey data can best predict the Republican share of the national popular vote within about two points. This project does three things:

1. **Replicates** the paper's Table 1 for 2012, 2016, and 2020 across six estimation strategies, from simple aggregation to Bayesian logit.
2. **Critiques** the design. Notably, the logit model does not appear hierarchical as described in the paper. Moreover, the models are evaluated on the same data it was tuned on.
3. **Extends** the logit model with a two-step structure and leave-one-cycle-out validation, so each test election is never seen during training.

**TL;DR:** While the replication reproduces the paper's accuracy, my extension to the model results in both over and under estimating by 10–12 points.

## Method
### Camatarri's Best Model Form: Bayesian logistic regression with MCMC

| Component | Form | Role |
|---|---|---|
| **Prior** | p(β), e.g. β ~ N(0, σ²) | Beliefs about the coefficients |
| **Likelihood** | p(y \| X, β) | Bernoulli-logit: P(Republican) = logit⁻¹(Xβ) |
| **Posterior** | p(β \| y, X) | Full distribution over coefficients; no closed form for a logit |

Because the posterior has no closed form, MCMC draws samples from it instead of solving it directly:

1. **Propose:** draw a candidate β\* near the chain's current state.
2. **Accept:** accept with probability min(1, posterior ratio); otherwise stay put. The normalizing constant cancels.
3. **Repeat:** run thousands of steps, drop burn-in, and check convergence (R-hat, trace plots).
4. **Summarize:** the draws approximate the posterior, giving means, 95% credible intervals, and predictive draws.

With a normal prior, this behaves much like a ridge-penalized (L2) logit.

### Original results: Camatarri (2025), Table 1

Republican presidential candidate support, estimates vs. actual results (%). Parentheses show 95% confidence intervals.

| Year | Republican Candidate | Simple Aggregation (unweighted) | Simple Aggregation (weighted) | Logit Model (0.5 Threshold) | Logit Model (Average Predicted Probability) | Bayesian Logit (0.5 Threshold) | Bayesian Logit (Average Predicted Probability) | Actual Popular Support |
|---|---|---|---|---|---|---|---|---|
| 2012 | Romney | 38.1<br>(36.7–39.5) | 43.7<br>(41.7–45.7) | 47.5<br>(44.6–50.5) | 49.1<br>(46.1–52.09) | 47.9<br>(45.3–50.6) | 49.1<br>(46.5–51.7) | 47.2 |
| 2016 | Trump | 41.3<br>(39.7–43) | 40.7<br>(38.7–42.6) | 44.4<br>(42.0–46.7) | 46.28<br>(43.9–48.6) | 44.4<br>(42.2–46.6) | 46.5<br>(44.3–48.7) | 46.1 |
| 2020 | Trump | 42.8<br>(41.6–43.9) | 43.7<br>(42.2–45.3) | 43.5<br>(41.8–45.3) | 45.6<br>(43.8–47.3) | 43.2<br>(41.5–44.8) | 45.4<br>(43.7–47) | 46.9 |

## Replication

- **Data:** ANES pre-election waves for 2012, 2016, and 2020, each subset individually
- **Predictors:** economic disapproval, personal finances, trust in government, ideology, demographics, and state effects

### Replication results: Table 1

Replicated Republican presidential candidate support, estimates vs. actual results (%). Parentheses show 95% confidence intervals.

| Estimation Strategy | 2012 (Romney) | 2016 (Trump) | 2020 (Trump) |
|---|---|---|---|
| Simple Aggregation (unweighted) | 38.1 (36.7–39.5) | 41.3 (39.7–43.0) | 42.8 (41.6–43.9) |
| Simple Aggregation (weighted) | 43.7 (41.7–45.7) | 40.7 (38.7–42.6) | 43.7 (42.2–45.3) |
| Logit Model (0.5 Threshold) | 47.5 (44.6–50.5) | 44.4 (42.0–46.7) | 43.5 (41.8–45.3) |
| Logit Model (Avg. Predicted Prob.) | 49.1% (46.1–52.09) | 46.28% (43.9–48.6) | 45.6% (43.8–47.3) |
| Bayesian Logit (0.5 Threshold) | 47.9% (45.3–50.6) | 44.4% (42.2–46.6) | 43.2% (41.5–44.8) |
| Bayesian Logit (Avg. Predicted Prob.) | 49.1% (46.5–51.7) | 46.5% (44.3–48.7) | 45.4% (43.7–47.0) |
| **Actual Popular Support** | **47.2%** | **46.1%** | **46.9%** |

The replicated predictions land within about two points of the actual Republican vote share every time. That is impressive, and also suspicious.

## Three Issues

1. **In-sample selection.** The model is tuned against the same actual vote share it is later judged on. There is no train/validate/test split.
2. **Not truly hierarchical.** The paper describes a two-step model, but the Stata code is a single flat logit regression.
3. **The prior adds little.** A normal prior makes the Bayesian model behave much like an L2-penalized logit, so the MCMC does not seem to add any effect.

## My Solution

**1) Two-step model**

- **Step 1 (Support):** economic approval, personal finances, trust in government, ideology
- **Step 2 (Vote):** predicted support from Step 1, feeling thermometer toward the Republican candidate, demographics

**2) Leave-one-cycle-out validation**

| Train | Test |
|---|---|
| 2012 + 2016 | 2020 |
| 2012 + 2016 + 2020 | 2024 (newly released ANES data) |

The test election is never seen during training.

## Extension Results

Both predictions miss, and neither 95% interval contains the actual result.

| Test year | Predicted R share | Actual R share | Error |
|---|---|---|---|
| 2020 | 59.1% | 46.9% | **+12.2 pts** (overshoot) |
| 2024 | 39.9% | 49.8% | **−9.9 pts** (undershoot) |

Adding a third training year did not help; the error simply flipped direction. Same model family, inversed results.

## Thoughts on Shortcomings

These are my working explanations for the out-of-sample miss, albeit not formally tested causes.

- **The predictors' meaning changes with the incumbent.** Economic disapproval pushes voters toward the Republican candidate when a Democrat holds the White House and away from them when a Republican does. A model trained on 2012 and 2016 learns the first relationship and then applies it to 2020, with Trump as the incumbent. That fits the +12.2 point overshoot. The 2024 test faces the reverse mismatch, and training on 2020 did not fix it.
- **The candidate-specific term does not transfer.** The Republican feeling thermometer measures attitudes toward Romney, then Trump. Its coefficient is learned on one set of candidates and applied to another.
- **State effects do not carry across cycles.** A state's partisan lean in one year is a weak guide to the next, so these terms add noise out of sample.
- **Only two test elections.** Two held-out cycles are too few to say whether the errors are systematic or just bad luck. Within-cycle accuracy was never evidence of forecasting ability.
- **The 0.5 threshold and ANES sample limits.** Survey nonresponse and a single fixed cutoff for predicting each respondent's vote can both skew the aggregated share.

## Final Takeaways
1. **Unnecessary added complexity.** The Bayesian logit with a normal prior behaves like a ridge-penalized logit, so the MCMC adds computation but no predictive gain.
2. **In-sample accuracy =/= forecasting accuracy.** The original paper's two-point errors disappear when the model has to predict an election it has not seen.
3. **Validate the way you would forecast.** Leave-one-cycle-out validation is the minimum fair test for election models, and the paper does not use it.
4. **More data does not guarantee a better model.** Adding 2020 to the training set flipped the error from +12.2 to −9.9 points. The model's problem is structural, not a shortage of data.
5. **Invest in variable selection, not model.** Rather than focusing on fancy model forms, political forecasters ought to consider more robust variables that better capture voter intention.

# Citations

Camatarri S. Predicting Popular-vote Shares in US Presidential Elections: A Model-based Strategy Relying on Anes Data. PS: Political Science & Politics. 2025;58(2):253-257. doi:10.1017/S1049096524000933

Camatarri, Stefano, 2025, "Replication Data for: Predicting Popular Vote Shares in US Presidential Elections: a Model-Based Strategy Relying on ANES Data", https://doi.org/10.7910/DVN/RTTI71, Harvard Dataverse, V1, UNF:6:6M3BXxJFdq5DrpNk7i98ZQ== [fileUNF]

American National Election Studies. 2026. ANES Time Series
Cumulative Data File [dataset and documentation]. February 5, 2026
version. www.electionstudies.org
