---
title: "LPC Setting Strategy for ~1% Failure Rate"
author: "Kyungmin In, GCCL"
date: "2025-10-01"
site: bookdown::bookdown_site
documentclass: book
bibliography: [book.bib, packages.bib]  
description: |
  This book introduces statistical methods for determination of LPC concentration for ADA assay.
  Topics include statistical analysis for determination of LPC concentration.
link-citations: yes
github-repo: rstudio/bookdown-demo
editor_options: 
  markdown: 
    wrap: sentence
---

# Introduction {.unnumbered}

> *“For the low-positive QC sample, we recommend that a concentration be selected that, upon statistical analysis, would lead to the rejection of an assay run 1% of the time.\
> In this way, the sponsor ensures that the assay is performing as expected and that subject samples are correctly evaluated.”*\
> — **U.S. FDA, Immunogenicity Testing of Therapeutic Protein Products (2019)**

This recommendation defines the conceptual anchor for setting the **Low Positive Control (LPC)** in ADA assays.
Statistically, it corresponds to designing the LPC such that approximately **1% of its measurements fall below the cut point (CP)** — i.e., the “1% fail zone.”





<div class="figure" style="text-align: center">
<img src="_main_files/figure-html/unnamed-chunk-2-1.png" alt="Conceptual illustration of SCP–LPC relationship and 1% failure region" width="672" />
<p class="caption">(\#fig:unnamed-chunk-2)Conceptual illustration of SCP–LPC relationship and 1% failure region</p>
</div>

In practice, many laboratories now express the Screening Cut Point (SCP) in concentration units (rather than signal units) using calibration-based regression,and derive the LPC concentration by applying a one-sided t0.99 multiplier to the SCP estimate.\
In the next section, we will examine:

1.  What this transformation means statistically,\
2.  Why the current practice can underestimate or overestimate the real 1% failure probability, and\
3.  How to interpret such deviation in Titer assay evaluations.

<!--chapter:end:index.Rmd-->

# Author  {-}

My name is Kyungmin In, and I am the head of the Research Unit at **GCCL** (https://eng.gccl.co.kr/).I have worked as a bioanalytical team leader for many years at several companies. My academic background includes a Ph.D. in molecular biology, with additional studies in immunology. During my Ph.D. in Germany, I focused on researching rare genetic diseases. I am particularly interested in automation and reproducible data generation and analysis for bioanalysis, which has led me to explore tools like **R**. Additionally, I have experience using commercial systems like **Watson LIMS** (Thermo Fisher Scientific) for efficient data management and analysis, in line with the company's goals.


<!--chapter:end:00-author.Rmd-->

# Chapter 1: Statistical Interpretation of the 1% Failure Rule {.unnumbered}

The 1% failure rate recommended by the FDA defines a **probabilistic design condition** between the *Screening Cut Point (SCP)* and the *Low Positive Control (LPC)*.\
This relationship can be formalized and interpreted in terms of two independent random variables.

------------------------------------------------------------------------

## 1. Probabilistic Definition {.unnumbered}

Let the assay signal for negative samples be $Y_{SCP}$ and for the low-positive control be $Y_{LPC}$. The cut point $CP$ represents the common decision boundary between them.

$$
P(Y_{SCP} \le CP) = 0.99, \quad P(Y_{LPC} \le CP) = 0.01
$$

These two statements describe the same threshold from opposite perspectives:

-   From the **SCP side**, 99% of negative samples are below the cut point.

-   From the **LPC side**, only 1% of positive samples fall below it — defining the *1% LPC failure probability*.

------------------------------------------------------------------------

## 2. Standardized Representation {.unnumbered}

When both distributions are assumed approximately normal,

$$
Z_{SCP} = \frac{CP - \mu_{SCP}}{\sigma_{SCP}} = z_{0.99} = 2.326
$$ $$
Z_{LPC} = \frac{CP - \mu_{LPC}}{\sigma_{LPC}} = z_{0.01} = -2.326
$$

Thus, the expected LPC mean is roughly $z_{0.99}$ standard deviations above the cut point when both distributions share similar variability.

------------------------------------------------------------------------

## 3. Variance Combination Principle {.unnumbered}

In practice, SCP and LPC are **independent** sources of variability.\
When evaluating the probability that an LPC measurement falls below CP, we consider the difference:

$$
X = Y_{LPC} - CP
$$

Then:

$$
Var(X) = Var(Y_{LPC}) + Var(CP) - 2\,Cov(Y_{LPC}, CP)
$$

Since $Cov(Y_{LPC}, CP) = 0$, it follows that:

$$
Var(X) = \sigma_{LPC}^2 + \sigma_{SCP}^2
$$

Therefore, the 1% failure rate is defined under **joint uncertainty** from both distributions, not from SCP or LPC alone.

------------------------------------------------------------------------

## 4. Combined Expression for LPC Mean {.unnumbered}

To ensure a 1% failure rate:

$$
P(X \le 0) = 0.01 \Rightarrow
\frac{0 - (\mu_{LPC} - CP)}{\sqrt{\sigma_{LPC}^2 + \sigma_{SCP}^2}} = z_{0.01}
$$

Rearranging yields:

$$
\boxed{
\mu_{LPC} = CP + z_{0.99}\,\sqrt{\sigma_{SCP}^2 + \sigma_{LPC}^2}
}
$$

This is the **fundamental LPC setting equation**, showing that the LPC mean must exceed the cut point by a margin proportional to the *combined analytical variance*.

------------------------------------------------------------------------

## 5. Simplified Practical Form {.unnumbered}

In most validation settings, $\sigma_{LPC}$ is unknown because the LPC material does not yet exist when the cut point is determined.\
Hence, it is set to zero for practical estimation:

$$
\mu_{LPC} \approx \mu_{SCP} + k\,\sigma_{SCP}
$$

where *k* depends on available data and conservativeness:

| k value | Statistical basis | Typical context | Approx. effect |
|------------------|-------------------|------------------|------------------|
| $z_{0.99}=2.326$ | Normal, n ≥ 6 | Standard practice | \~1% fail |
| $t_{0.99,df=n-1}$ | Limited data | Conservative | Slightly higher LPC |
| $t_{0.95,df=n-1}$ | Small n or critical assays | Very conservative | \<1% fail |

------------------------------------------------------------------------

## 6. Interpretation and Limitations {.unnumbered}

The theoretical 1% failure rate assumes that:

1.  SCP and LPC are normally distributed and independent,\
2.  The SCP estimate ($\mu_{SCP}, \sigma_{SCP}$) remains stable over time, and\
3.  Analytical precision at the LPC level is comparable to that at the SCP level.

In real assay runs, deviations from these assumptions are common, i.e., $\sigma_{SCP} \ne \sigma_{LPC}$.  
Therefore,

$$
\begin{aligned}
P(\mathrm{LPC} \le CP)
&= \Phi\!\left( \frac{CP - \mu_{\mathrm{LPC}}}{\sigma_{\mathrm{LPC}}} \right) \\[6pt]
&= \Phi\!\left( 
\frac{
\mu_{\mathrm{SCP}} + z_{0.99}\sigma_{\mathrm{SCP}}
- (\mu_{\mathrm{SCP}} + z_{0.99}\sigma_{\mathrm{SCP}}) - z_{0.99}\sigma_{\mathrm{SCP}}
}{
\sigma_{\mathrm{LPC}}
}
\right) \\[6pt]
&= \Phi\!\left(
-\; z_{0.99} \frac{\sigma_{\mathrm{SCP}}}{\sigma_{\mathrm{LPC}}}
\right)
\end{aligned}
$$

It indicates that 

-   If **LPC variance** is higher than that of SCP, actual failure rates may exceed 1%.

-   If **SCP drifts upward** over time, the empirical failure rate may drop below 1%.

Therefore, the 1% rule should be viewed as a **statistical design target**, not as an empirical constant.

------------------------------------------------------------------------

## 7. Bridge to Practical Evaluation {.unnumbered}

In many titer-based ADA assays, the SCP is converted from signal to *concentration units* using a linear calibration model.\
Then, a one-sided $t_{0.99}$ is applied on the concentration scale to set the LPC concentration.

While convenient, this practice implicitly assumes **equal variance across the calibration domain** —\
an assumption that does not always hold, particularly when dilutional nonlinearity or background noise affects low-concentration regions.

In the next chapter, we will analyze how this conversion impacts the effective failure probability,\
and how to interpret or adjust LPC design when the signal–concentration relationship is not strictly linear.

<!--chapter:end:01-interpretation.Rmd-->

# Chapter 2: Signal-to-Concentration Translation and Its Statistical Limitations {.unnumbered}

In common ADA assay practice, the **Screening Cut Point (SCP)**—originally determined on the *signal scale*—is later expressed as a *concentration value* using the dilution curve from the positive control (PC). 

> *"...During development, sensitivity may be assessed by testing serial dilutions of a positive control antibody of known concentration, using individual or pooled matrix from treatment-naïve subjects. The dilution series should be no greater than two- or threefold, and a minimum of five dilutions should be tested. The sensitivity can be calculated by interpolating the linear portion of the dilution curve to the assay cut-point..."*
>
> — **U.S. FDA, Immunogenicity Testing of Therapeutic Protein Products (2019)**

In most cases, the SCP lies between two adjacent PC dilutions. Connecting those two points yields a straight line that defines the local signal–concentration mapping:

$$
S = \beta_0 + \beta_1 C
$$

where

$$
\beta_1 = \frac{S_2 - S_1}{C_2 - C_1}, \qquad
\beta_0 = S_1 - \beta_1 C_1.
$$

This is not a statistical regression in the conventional sense—it is **linear interpolation** between two points. Mathematically, however, it is identical to the ordinary least-squares (OLS) regression fitted to exactly two observations.

------------------------------------------------------------------------

## Proof: Two-Point Regression ≡ Linear Interpolation {.unnumbered}

Let the data be $(C_1,S_1)$ and $(C_2,S_2)$ with $C_1 \ne C_2$.

OLS coefficients are

$$
\hat\beta_1 =
\frac{\sum (C_i-\bar C)(S_i-\bar S)}{\sum (C_i-\bar C)^2}
= \frac{S_2 - S_1}{C_2 - C_1},
\quad
\hat\beta_0 = \bar S - \hat\beta_1 \bar C
= S_1 - \hat\beta_1 C_1.
$$

Substituting back gives

$$
S(C) = S_1 + \frac{S_2 - S_1}{C_2 - C_1}\,(C - C_1),
$$

which is exactly the **interpolation formula**.\
Because both points lie on this line, residuals are zero and no separate linearity test can be defined.

------------------------------------------------------------------------

## Inverse Mapping {.unnumbered}

The corresponding concentration for any target signal $S_\ast$ is obtained by inversion:

$$
C_\ast = C_1 + \frac{S_\ast - S_1}{S_2 - S_1}\,(C_2 - C_1)
       = \frac{S_\ast - \beta_0}{\beta_1}.
$$

Thus, the apparent “conversion of SCP signal to concentration” is a **deterministic geometric operation**, not a statistical estimation.

------------------------------------------------------------------------

## Practical Implication {.unnumbered}

-   The slope (β₁) and intercept (β₀) are **geometric parameters** connecting two known dilution points.\
-   No independent *linearity assessment* is applicable, since two points always define a unique line.\
-   Reported concentration values derived this way should therefore be understood as *interpolated representations* of the original signal domain.\
-   The true 1 % LPC-failure probability remains defined in the *signal scale*, consistent with the FDA principle:

> “…lead to the rejection of an assay run 1 % of the time.”

------------------------------------------------------------------------

### Note on Directionality and % Inhibition Scale {.unnumbered}

The interpolation assumes a **monotonic** relationship between signal and concentration within the local range surrounding the SCP.

-   In **bridging ADA assays**, the signal increases with analyte concentration ($S_2 > S_1, C_2 > C_1$), producing a **positive slope**.
-   In **competitive or inhibition-type assays**, the signal decreases with increasing analyte concentration ($S_2 < S_1, C_2 > C_1$), leading to a **negative slope**.

Despite this change in direction, the same **linear interpolation principle** applies because the function remains monotonic.

In **confirmation assays**, responses are typically expressed as **percent inhibition (%Inhibition)** instead of raw signal, defined as:

$$
\%Inhibition = 100 \times \left(1 - \frac{S_{\text{drug-spiked}}}{S_{\text{drug-unspiked}}}\right).
$$

Here, $S_{\text{drug-spiked}}$ is the mean signal measured in wells containing excess drug,\
and $S_{\text{drug-unspiked}}$ is the mean signal from unspiked (screening) wells.\
This transformation simply reverses the signal axis while preserving a linear and monotonic mapping.\
Therefore, the same **local linear interpolation** principle applies to concentration translation in both screening and confirmation formats.

------------------------------------------------------------------------

## Summary {.unnumbered}

-   The common practice of expressing SCP and LPC in concentration units is based on **two-point linear interpolation**, mathematically identical to a 2-point OLS regression.\
-   Because the interpolation passes exactly through both dilution points, **linearity testing is unnecessary** in this local range.\
-   The statistical design (1 % failure probability) must always be referenced to the signal domain; concentration values merely provide a convenient reporting scale.

<!--chapter:end:02-signal_to_concentration.Rmd-->

# Chapter 3: Impact of Ignoring LPC Variance on the True Failure Rate {.unnumbered}

Even though the FDA’s 1% rule defines a clear statistical target, the practical failure probability depends critically on how we treat the **LPC variance (σ²_LPC)**.

If we assume that only the SCP variance matters (i.e., treat CP as fixed), we effectively underestimate total uncertainty — which can lead to fluctuating failure rates from run to run.

The following illustration demonstrates this effect using simulated normal distributions for SCP and LPC under different variance assumptions.

------------------------------------------------------------------------

## 1. Concept and Setup {.unnumbered}

Let\
$$
CP = \mu_{SCP} + z_{0.99}\sigma_{SCP}
$$\
be the 99th percentile of the SCP distribution — the shared decision boundary.

For LPC, three scenarios are considered:

| Case             | σLPC         | Description          |
|------------------|--------------|----------------------|
| Equal variance   | σLPC = σSCP  | Typical baseline     |
| Smaller variance | σLPC \< σSCP | Very precise LPC     |
| Larger variance  | σLPC \> σSCP | High variability LPC |

Two LPC mean-setting rules are compared:

1.  **Combined variance design (recommended):**\
    $$
    \mu_{LPC} = CP + z_{0.99}\sqrt{\sigma_{SCP}^2+\sigma_{LPC}^2}
    $$

2.  **Naïve design (incorrect):**\
    $$
    \mu_{LPC} = CP + z_{0.99}\sigma_{LPC}
    $$ which ignores the variability of CP itself.

If σLPC differs from σSCP, the naïve approach no longer guarantees the intended 1% failure rate.

------------------------------------------------------------------------

<img src="assets/figs/cp_lpc_facets.png" style="display: block; margin: auto;" />


------------------------------------------------------------------------

## 2. Interpretation {.unnumbered}

The panels show how the failure rate behaves under different assumptions:

-   Equal σ: Both approaches perform similarly, because total variance ≈ 2σ².

-   Smaller σLPC: The naïve method overestimates precision, setting μLPC too close to CP —the actual fail rate rises to \>1%.

-   Larger σLPC: The naïve method overcompensates, placing μLPC too far right — resulting in fail rates well below 1%, making the assay unnecessarily insensitive.

This proves mathematically that the 1% rule is only stable when both variances are accounted for. Ignoring either σSCP or σLPC introduces run-to-run variability in the observed failure rate.

------------------------------------------------------------------------

## 3. Theoretical Proof {.unnumbered}

Let

$$
CP \ = \ \mu_{SCP} \ + \ z_{0.99}\sigma_{SCP}, \quad \mu_{LPC} \ = \ CP \ + \ z_{0.99}\sigma_{LPC}  
$$

Then the true probability of LPC $\le$ CP is:

$$
P(LPC \le CP) \ = \ \Phi(\frac{CP - \mu_{LPC}}{\sqrt{\sigma^2_{SCP} + \sigma^2_{LPC}}}) \ = \Phi(\frac{ -z_{0.99} \mu_{LPC}}{\sqrt{\sigma^2_{SCP} + \sigma^2_{LPC}}}) 
$$

Therefore, the combined-variance formula

$$
\mu_{LPC} \ = \ CP + z_{0.99}\sqrt{\sigma^2_{SCP} + \sigma^2_{LPC}}
$$

is the only form that guarantees a stable 1% theoretical failure rate under independence.

------------------------------------------------------------------------

## 4. Practical Implication {.unnumbered}

-   Real assay systems always have nonzero σSCP and σLPC.\
-   If either component is ignored, the designed LPC may fail more (or less) often than intended.\
-   Observed variability in LPC pass/fail outcomes across validation runs is therefore a diagnostic indicator of whether the combined-variance principle was properly implemented.

In summary, the “1% fail” condition is not a property of the LPC itself, but of the joint SCP–LPC system.

------------------------------------------------------------------------

## 5. Optional Visualization of $\triangle$ = LPC- CP Distribution {.unnumbered}

The difference variable

$$
 \triangle \ = \ Y_{LPC} - CP
$$

follows

$$
\triangle \sim N(\mu_{LPC} \ - \ CP, \  \sqrt{\sigma^2_{LPC}\ + \ \sigma^2_{SCP}})
$$   


and failure corresponds to $\triangle \le$ 0.

The following figure shows that when μLPC is set using the combined-variance approach, the shaded tail remains consistently $\approx$ 1% regardless of σLPC.   


<img src="assets/figs/cp_lpc_delta.png" style="display: block; margin: auto;" />

------------------------------------------------------------------------

## Summary Points {.unnumbered}

-   Treating CP as a fixed constant (ignoring σSCP) violates the definition of the 1% failure condition.\
-   The naïve formulas' apparent simplicity hides a systematic bias that grows with σLPC.\
-   The combined-variance approach ensures theoretical consistency and empirical stability\
-   This distinction explains why observed LPC failure rates "Wander" even under well-controlled conditions — it is a mathematical inevitability when σ terms are mismatched.

<!--chapter:end:03-impact_of_ignoring_LPC_variance.Rmd-->

# Chapter 4: Statistical Stability and Ethical Adjustment of LPC Design {.unnumbered}

The **1 % LPC failure rate** is a *design probability*, not a target to be “achieved” by force. No analyst can “make” an assay fail exactly 1 % of the time — it is a probabilistic outcome that becomes evident only after sufficient data accumulation.

------------------------------------------------------------------------

## 1. The Meaning of 1 % in Practice {.unnumbered}

The 1 % rule defines the *expected* fraction of low-positive results that will fall below the cut point under stable analytical variability.\
It is not a quality-control quota to be *met* every week.

$$
P(Y_{LPC} \le CP) = 0.01
$$

This probability is guaranteed only **on average**, assuming the underlying variance structure remains constant.

Therefore:

-   A single run showing 2 % or even 3 % LPC failure does **not** imply that the assay has degraded.

-   Conversely, a run with 0 % failures does **not** mean the assay improved. Both are simply random realizations around a long-term expectation of 1 %.

------------------------------------------------------------------------

## 2. Why Arbitrary LPC Adjustment Is Misleading {.unnumbered}

Raising the LPC concentration every time the observed failure rate exceeds 1 % breaks the statistical design. Such adjustment replaces a **probabilistic specification** with a **moving empirical target**, masking the true assay performance.

$$
\text{Observed Fail Rate} \neq \text{Designed Probabilistic Threshold}
$$

When the underlying analytical variance or cut-point drift is not addressed, artificially increasing the LPC signal only hides the problem while inflating the assay’s apparent tolerance.

------------------------------------------------------------------------

## 3. The Correct Statistical View {.unnumbered}

If the empirical failure rate persistently deviates from 1 %, the cause lies in the *variance model*, not in the LPC concentration.

Possible sources include:

-   Long-term drift in SCP distribution (shift of μ or σ)

<!-- -->

-   Change in analytical precision between validation and operation

-   Plate-to-plate heterogeneity or operator effect

These require statistical investigation — *not ad-hoc signal inflation*.

------------------------------------------------------------------------

## 4. Probabilistic Convergence {.unnumbered}

Let $f_t$ be the observed LPC failure rate after *t* independent runs.

$$
f_t = \frac{1}{t}\sum_{i=1}^t I(Y_{LPC,i} \le CP)
$$

By the **Law of Large Numbers**,\
$$
\lim_{t \to \infty} f_t = 0.01
$$provided that the assay system remains stationary (same mean and variance structure).\
Thus, short-term deviations are expected and self-correcting if the system is well controlled.

------------------------------------------------------------------------

## 5. GCCL’s Principle {.unnumbered}

At GCCL, we interpret the 1 % criterion as a **statistical stability metric**, not a performance quota.\
Our internal immunogenicity monitoring framework applies quantitative checks **only when necessary**—for example, when the empirical LPC failure rate begins to rise or persistently deviates from expectation.\
Typical statistical diagnostics include:

-   **Distributional drift of SCP signals (mean and variance)** when the LPC failure rate shows a sustained increase or unstable pattern.\
-   **Estimation of recent LPC variance** to determine whether analytical precision at the low-signal region has changed compared with validation data.\
-   **Evaluation of concordance between theoretical and empirical failure rates**, assessing whether the designed 1 % criterion still holds under current assay variability.

If divergence is detected, we analyze the underlying statistical source— variance inflation, calibration shift, or matrix effect—before considering any physical change to the LPC material.

This ensures that assay integrity is maintained by *statistical traceability*, not by arbitrary concentration tuning.

------------------------------------------------------------------------

## 6. Summary {.unnumbered}

-   The 1 % failure rate is a probabilistic expectation, not a controllable output.\
-   LPC adjustment should never be a first-line response to random variation.\
-   Persistent deviation signals a change in variance structure, not in biology.\
-   GCCL’s philosophy is to maintain analytical stability through **continuous statistical surveillance**,\
    allowing the 1 % condition to emerge naturally from the system’s true performance.

<!--chapter:end:04-ethnical_adjustment_of_lpc_design.Rmd-->

# Final Summary {.unnumbered}

The 1 % LPC failure rate represents a **statistical property**, not a controllable performance metric.\
It emerges naturally when the assay’s mean and variance structure are stable and correctly characterized.

Key implications are as follows:

1.  **Probability, not control:**\
    The 1 % rule defines an expected long-term proportion, not a run-by-run target to “fix.”\
    Temporary deviations are part of the probabilistic process.

2.  **Adjustment must be analytical, not arbitrary:**\
    When failure rates drift, the solution lies in variance analysis, not in raising LPC concentration.

3.  **Statistical vigilance:**\
    Continuous observation of SCP distribution and LPC precision provides early warning of genuine analytical drift.

4.  **Integrity through traceability:**\
    Maintaining statistical traceability ensures that assay performance remains defensible, reproducible, and regulatorily transparent.

------------------------------------------------------------------------

In summary, the robustness of an ADA assay does not come from forcing the LPC to succeed, but from allowing its designed probability to manifest under a statistically stable system. At GCCL, we regard the **1 % rule as a test of analytical integrity**—a benchmark that validates the system itself, not the analyst’s ability to adjust it.

<!--chapter:end:05-summary.Rmd-->

