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

Placeholder



<!--chapter:end:index.Rmd-->

# Author  {-}

My name is Kyungmin In, and I am the head of the Research Unit at **GCCL** (https://eng.gccl.co.kr/).I have worked as a bioanalytical team leader for many years at several companies. My academic background includes a Ph.D. in molecular biology, with additional studies in immunology. During my Ph.D. in Germany, I focused on researching rare genetic diseases. I am particularly interested in automation and reproducible data generation and analysis for bioanalysis, which has led me to explore tools like **R**. Additionally, I have experience using commercial systems like **Watson LIMS** (Thermo Fisher Scientific) for efficient data management and analysis, in line with the company's goals.


<!--chapter:end:00-author.Rmd-->


# Chapter 1: Statistical Interpretation of the 1% Failure Rule {.unnumbered}

Placeholder


## 1. Probabilistic Definition {.unnumbered}
## 2. Standardized Representation {.unnumbered}
## 3. Variance Combination Principle {.unnumbered}
## 4. Combined Expression for LPC Mean {.unnumbered}
## 5. Simplified Practical Form {.unnumbered}
## 6. Interpretation and Limitations {.unnumbered}
## 7. Bridge to Practical Evaluation {.unnumbered}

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

## Summary {.unnumbered}

-   The common practice of expressing SCP and LPC in concentration units is based on **two-point linear interpolation**, mathematically identical to a 2-point OLS regression.\
-   Because the interpolation passes exactly through both dilution points, **linearity testing is unnecessary** in this local range.\
-   The statistical design (1 % failure probability) must always be referenced to the signal domain; concentration values merely provide a convenient reporting scale.

<!--chapter:end:02-signal_to_concentration.Rmd-->


# Chapter 3: Impact of Ignoring LPC Variance on the True Failure Rate {.unnumbered}

Placeholder


## 1. Concept and Setup {.unnumbered}
## 2. Interpretation {.unnumbered}
## 3. Theoretical Proof {.unnumbered}
## 4. Practical Implication {.unnumbered}
## 5. Optional Visualization of $\triangle$ = LPC- CP Distribution {.unnumbered}
## Summary Points {.unnumbered}

<!--chapter:end:03-impact_of_ignoring_LPC_variance.Rmd-->


# Chapter 4: Statistical Stability and Ethical Adjustment of LPC Design {.unnumbered}

Placeholder


## 1. The Meaning of 1 % in Practice {.unnumbered}
## 2. Why Arbitrary LPC Adjustment Is Misleading {.unnumbered}
## 3. The Correct Statistical View {.unnumbered}
## 4. Probabilistic Convergence {.unnumbered}
## 5. GCCL’s Principle {.unnumbered}
## 6. Summary {.unnumbered}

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

