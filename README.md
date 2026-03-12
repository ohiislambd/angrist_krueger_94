Identification Strategy in Ashenfelter & Krueger (1994)
================
Ohi Islam

------------------------------------------------------------------------

# 1. The Core Identification Problem

Estimating the causal return to schooling is difficult because schooling
is correlated with **unobserved ability and family background**.

In a standard wage equation:

$$
\ln w_i = \beta S_i + X_i \gamma + u_i
$$

OLS estimates of $\beta$ may be biased if

$$
\text{Cov}(S_i,u_i) \neq 0
$$

because more able individuals may both obtain more education and earn
higher wages. This is the **ability bias problem**.

------------------------------------------------------------------------

# 2. Twin Fixed Effects Strategy

The paper’s main identification strategy is to compare **genetically
identical twins**.

Identical twins share:

- genetics  
- family background  
- early environment

Thus these common factors can be treated as **family fixed effects**.

The wage equation for twin $j$ in family $i$ is:

$$
y_{ji} = X_i\alpha + Z_{ji}\beta + A_i + \varepsilon_{ji}
$$

where

- $A_i$ = unobserved family effect  
- $Z_{ji}$ = variables that differ across twins (especially schooling)

Taking **within-twin differences** removes the family component:

$$
y_{1i}-y_{2i} = \beta(S_{1i}-S_{2i}) + (\varepsilon_{1i}-\varepsilon_{2i})
$$

This **fixed-effects estimator** identifies the return to schooling
using variation in schooling within identical twin pairs.

## Identification Assumption

Conditional on family fixed effects:

$$
\text{Cov}(S_{1i}-S_{2i}, \varepsilon_{1i}-\varepsilon_{2i}) = 0
$$

Thus any difference in wages between twins is attributed to differences
in schooling.

------------------------------------------------------------------------

# 3. Detecting Selection Effects

The authors also estimate a **reduced-form system** that allows
schooling of one twin to affect the other twin’s wage equation through
shared family characteristics.

This allows them to measure **selection effects**:

- if high-ability families produce both higher wages and more
  schooling  
- then both twins’ schooling may appear in each other’s wage equations

They estimate both:

- pooled regressions  
- twin fixed-effects regressions

to compare the magnitude of ability bias.

------------------------------------------------------------------------

# 4. Measurement Error Problem

A key insight of the paper is that **measurement error in schooling is
severe**.

Schooling is self-reported, so

$$
S_{obs} = S + v
$$

Measurement error leads to **attenuation bias in OLS estimates**.

This problem is even worse for **fixed-effects estimators**, because
differencing amplifies measurement error when schooling levels of twins
are highly correlated.

------------------------------------------------------------------------

# 5. Instrumental Variables Using Twin Reports

To solve measurement error, the authors collect **two independent
measures of schooling**:

1.  each twin reports their own education  
2.  each twin reports their sibling’s education

These create instruments.

Example:

$$
S_{1}^{self} = S_1 + v_1
$$

$$
S_{1}^{twin} = S_1 + v_1'
$$

Since the measurement errors differ, one report can instrument for the
other.

In the twin difference equation:

$$
\Delta y_i = \beta \Delta S_i + \Delta \varepsilon_i
$$

they instrument

$$
\Delta S_i^{self}
$$

with

$$
\Delta S_i^{twin}
$$

to correct attenuation bias.

------------------------------------------------------------------------

# 6. Correcting Correlated Measurement Error

The authors also recognize that measurement errors may be **correlated
within twins**.

For example, a twin who exaggerates their own schooling may exaggerate
their sibling’s schooling as well.

They therefore construct **alternative instruments using cross-twin
differences**, which remain valid even if errors are correlated.

------------------------------------------------------------------------

# 7. Resulting Identification Framework

The paper combines **three identification components**:

### Twin fixed effects

- eliminate family ability and background

### Multiple reports of schooling

- detect and measure measurement error

### Instrumental variables

- correct attenuation bias from misreporting

This combination allows identification of the **causal return to
schooling**.

------------------------------------------------------------------------

# 8. Empirical Implication

After correcting for measurement error, the estimated return to
schooling rises substantially.

Typical estimates in the paper:

- OLS ≈ **8–9%**
- IV / corrected estimates ≈ **12–16% per year of schooling**

The authors conclude that earlier studies **underestimated returns to
education due to measurement error**.

------------------------------------------------------------------------

# Summary

Identification comes from:

- **within-identical-twin variation in schooling** (removes ability
  bias)
- **instrumenting schooling differences using sibling reports**
  (corrects measurement error)

------------------------------------------------------------------------
