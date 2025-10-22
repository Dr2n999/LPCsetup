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

# Hello bookdown 

All chapters start with a first-level heading followed by your chapter title, like the line above. There should be only one first-level heading (`#`) per .Rmd file.

## A section

All chapter sections start with a second-level (`##`) or higher heading followed by your section title, like the sections above and below here. You can have as many as you want within a chapter.

### An unnumbered section {-}

Chapters and sections are numbered by default. To un-number a heading, add a `{.unnumbered}` or the shorter `{-}` at the end of the heading, like in this section.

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

# Chapter 2: Statistical Interpretation of the 1% Failure Rule {.unnumbered}

# Signal-to-Concentration Translation and Its Statistical Limitations {.unnumbered}

In many laboratories, the **Screening Cut Point (SCP)** determined on the *signal scale*\
is later expressed as a *concentration value* using the calibration curve from the titer assay.\
The **Low Positive Control (LPC)** concentration is then computed as:

$$
C_{LPC} = C_{SCP} + t_{0.99,df=n-1} \times SD_{SCP,conc}
$$

This approach aligns with the regulatory intent — to ensure that the LPC sits one-sidedly above the SCP by a margin consistent with a 1% false-negative risk.\
However, this transformation introduces subtle but important limitations.

------------------------------------------------------------------------

## 1. Linear Assumption in Calibration {.unnumbered}

Let the calibration equation be:

$$
S = \beta_0 + \beta_1 C
$$

and its inverse (used for conversion):

$$
C = \frac{S - \beta_0}{\beta_1}
$$

This mapping assumes **strict linearity** between *signal* and *concentration* over the relevant range.\
In reality, near the lower end of the curve (around the SCP and LPC zone), signal response often exhibits **nonlinearity or saturation**, particularly in bridging ADA assays.

As a result:\\

-   The *apparent SD in concentration units* ($SD_{conc}$) is no longer proportional to the *true signal SD* ($SD_{signal}$).

-   The use of $t_{0.99} \times SD_{conc}$ can **underestimate or overestimate** the real 1% failure boundary depending on curve shape.

------------------------------------------------------------------------

## 2. Distortion of Variance under Transformation {.unnumbered}

The relationship between signal and concentration variability is governed by the derivative:

$$
Var(C) = \left(\frac{dC}{dS}\right)^2 Var(S)
$$

From the linear model $C = (S - \beta_0)/\beta_1$:

$$
\frac{dC}{dS} = \frac{1}{\beta_1}
$$

If the slope $\beta_1$ is constant, the variance scales simply with $1/\beta_1^2$.\
However, when the response curve deviates from linearity, $\beta_1$ becomes local (i.e., depends on concentration), causing **heteroscedasticity** — variance that changes with signal intensity.

Consequently:\\

-   A fixed $t_{0.99}$ multiplier in concentration units does **not** correspond to a fixed z-score in signal units.

-   The nominal 1% LPC failure rate may shift unpredictably.

------------------------------------------------------------------------

## 3. Effect of Nonlinear Calibration on LPC Failure Rate {.unnumbered}

Consider a mildly concave signal–concentration relationship (common in plate-based assays):

-   Around SCP: the local slope ($\beta_1$) is **steeper**, so small signal changes cause large concentration changes.\
    → The converted LPC concentration appears *artificially distant* from SCP (overly conservative).\
-   Around higher concentrations: slope flattens, making the same signal gap correspond to smaller concentration difference.\
    → The LPC appears *too close*, inflating empirical failure rates.

Thus, converting SCP and LPC to the concentration scale without adjusting for local slope can distort the intended 1% fail design.

------------------------------------------------------------------------

## 4. Recommended Interpretation and Practice {.unnumbered}

When applying the one-sided $t_{0.99}$ rule on the concentration scale:

1.  **Confirm approximate linearity** within ±20% of the SCP signal region.
    -   If nonlinearity exceeds \~10% from regression residuals, interpret the LPC concentration as *nominal* rather than *exact*.\
2.  **Preserve the original signal-based design** as the statistical reference.
    -   Continue monitoring LPC failure rate empirically in signal units.\
3.  **Report both scales** when possible:
    -   $CP_{signal}$, $CP_{conc}$
    -   $LPC_{signal,target}$, $LPC_{conc,reported}$
    -   and the implied failure rate derived from current run data.

This dual-scale reporting maintains traceability to the original FDA principle:\
\> “...lead to the rejection of an assay run 1% of the time.”

------------------------------------------------------------------------

## 5. Toward a More Robust LPC Design {.unnumbered}

In advanced practice, the translation step can be stabilized using a **local linearization** approach:

$$
C_{LPC} = f^{-1}(f(C_{SCP}) + z_{0.99} \cdot \sigma_{signal})
$$

where $f(\cdot)$ is the calibration function (possibly nonlinear).\
This preserves the 1% design property in the *signal domain* and only converts afterward.

Such an approach is statistically equivalent to **designing LPC in the signal scale and reporting in concentration units** —the most defensible compromise between theoretical rigor and operational simplicity.

------------------------------------------------------------------------

## 6. Key Takeaways {.unnumbered}

-   The one-sided $t_{0.99}$ approach is acceptable only if the signal–concentration relationship is nearly linear around the SCP region.\
-   Nonlinearity or slope variability introduces bias in the intended 1% fail probability.\
-   Robust design maintains the 1% target in the *signal domain*, while concentration conversion serves reporting convenience only.\
-   Regular empirical evaluation of LPC failure rate remains the ultimate validation of assay performance.

<!--chapter:end:02-signal_to_concentration.Rmd-->


# Chapter 3: Impact of Ignoring LPC Variance on the True Failure Rate {.unnumbered}

Placeholder


## 1. Concept and Setup
## 2. Interpretation

<!--chapter:end:03-impact_of_ignoring_LPC_variance.Rmd-->

