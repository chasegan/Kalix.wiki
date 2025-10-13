# Rainfall Weight Parameterization Using Sigmoid Transformation

## Overview

While Fors uses a "stick breaking" scheme for calibrating rainfall weights in catchment rainfall-runoff models, this page describes a fully-symmetric scheme which should be an improvement. This scheme separates the effect of total rainfall bias from the spatial distribution of weights across rainfall stations.

**Purpose:** Transform rainfall station weights (a₁, a₂, ..., aₙ) into calibration-friendly parameters:
- `bias`: Total rainfall multiplier (sum of all weights)
- `u₁, u₂, ..., uₙ₋₁`: Normalized parameters ∈ [0, 1] controlling weight distribution

**Key advantage:** All calibration parameters are bounded, symmetric (except reference station), and interpretable.

---

## Mathematical Formulation

### Notation
- `n` = number of rainfall stations
- `aᵢ` = weight for station i (i = 1 to n)
- `bias` = a₁ + a₂ + ... + aₙ (total weight/rainfall multiplier)
- `uᵢ` = normalized parameter for station i ∈ [0, 1] (i = 1 to n-1)
- Station n is the reference station
- `wᵢ` = intermediate unconstrained parameter

### Helper Functions
```
logit(u) = log(u / (1 - u))           // maps [0, 1] → (-∞, ∞)
sigmoid(w) = 1 / (1 + exp(-w))        // maps (-∞, ∞) → [0, 1]
             = exp(w) / (1 + exp(w))
```

---

## Forward Transformation
**From calibration parameters → rainfall weights**

### Input
- `bias` ∈ [bias_min, bias_max] (e.g., [0.5, 2.0])
- `u₁, u₂, ..., uₙ₋₁` ∈ [0, 1]

### Algorithm

**Step 1:** Convert normalized parameters to unconstrained weights
```
wᵢ = logit(uᵢ) = log(uᵢ / (1 - uᵢ))   for i = 1 to n-1
wₙ = 0                                  (reference station)
```

**Step 2:** Apply softmax transformation
```
Z = Σ exp(wᵢ) for i = 1 to n
  = exp(w₁) + exp(w₂) + ... + exp(wₙ₋₁) + 1

aᵢ = bias · exp(wᵢ) / Z   for i = 1 to n
```

**Step 3:** Compute catchment rainfall
```
catchment_rainfall(t) = a₁·timeseries₁(t) + a₂·timeseries₂(t) + ... + aₙ·timeseriesₙ(t)
```

### Properties
- Σaᵢ = bias (guaranteed)
- aᵢ > 0 for all i (always positive)
- aᵢ ∈ (0, bias) for all i

---

## Backward Transformation
**From rainfall weights → calibration parameters**

### Input
- `a₁, a₂, ..., aₙ` (current rainfall weights)

### Algorithm

**Step 1:** Compute bias
```
bias = a₁ + a₂ + ... + aₙ
```

**Step 2:** Normalize weights to get proportions
```
pᵢ = aᵢ / bias   for i = 1 to n
```
Note: Σpᵢ = 1

**Step 3:** Compute unconstrained weights (log-ratios relative to reference)
```
wᵢ = log(pᵢ / pₙ) = log(aᵢ / aₙ)   for i = 1 to n-1
wₙ = 0                               (reference station)
```

**Step 4:** Convert to normalized parameters via sigmoid
```
uᵢ = sigmoid(wᵢ) = 1 / (1 + exp(-wᵢ))   for i = 1 to n-1
                 = exp(wᵢ) / (1 + exp(wᵢ))
```

### Output
- `bias`
- `u₁, u₂, ..., uₙ₋₁` ∈ [0, 1]

---

## Parameter Interpretation

### The uᵢ parameters
- `uᵢ = 0.5` → Station i has **equal weight** to reference station n
- `uᵢ > 0.5` → Station i has **more weight** than reference station
- `uᵢ < 0.5` → Station i has **less weight** than reference station
- `uᵢ → 0` → Station i has **minimal weight** (aᵢ → 0)
- `uᵢ → 1` → Station i **dominates** (aᵢ → bias, others → 0)

### The bias parameter
- `bias = 1.0` → No overall rainfall bias
- `bias > 1.0` → Wet bias (total rainfall increased)
- `bias < 1.0` → Dry bias (total rainfall decreased)

---

## Implementation Notes

### Numerical Stability
1. **Boundary protection:** Logit undefined at u = 0 or u = 1
   - Option A: Clip parameters to [ε, 1-ε] where ε ≈ 0.001 to 0.01
   - Option B: Use constrained optimization that strictly respects (0, 1)

2. **Overflow prevention:** For large |wᵢ|, exp(wᵢ) can overflow
   - Use log-sum-exp trick: `log(Z) = log(Σexp(wᵢ)) = max(wᵢ) + log(Σexp(wᵢ - max(wᵢ)))`
   - Then: `aᵢ = bias · exp(wᵢ - log(Z))`

### Choosing Reference Station
- Select most reliable/central station
- Station with longest or most complete record
- Choice affects interpretation but not model expressiveness
- All other stations are treated symmetrically

### Calibration Bounds
```
bias ∈ [0.5, 2.0]      // allows ±100% adjustment
uᵢ ∈ [0.01, 0.99]      // practical bounds avoiding singularities
```

Or use unconstrained parameterization:
```
b ∈ (-∞, ∞)            // calibrate this
bias = exp(b)          // always positive
```

---

## Worked Example

**Setup:** 3 rainfall stations
- Station 3 = reference
- Calibration parameters: bias = 1.2, u₁ = 0.7, u₂ = 0.3

**Forward transformation:**
```
w₁ = log(0.7/0.3) = 0.847
w₂ = log(0.3/0.7) = -0.847
w₃ = 0

Z = exp(0.847) + exp(-0.847) + 1 = 2.333 + 0.429 + 1.000 = 3.762

a₁ = 1.2 × 2.333/3.762 = 0.744
a₂ = 1.2 × 0.429/3.762 = 0.137
a₃ = 1.2 × 1.000/3.762 = 0.319

Verify: 0.744 + 0.137 + 0.319 = 1.200 ✓
```

**Backward transformation:**
```
Given: a₁ = 0.744, a₂ = 0.137, a₃ = 0.319

bias = 0.744 + 0.137 + 0.319 = 1.200

p₁ = 0.744/1.200 = 0.620
p₂ = 0.137/1.200 = 0.114
p₃ = 0.319/1.200 = 0.266

w₁ = log(0.620/0.266) = 0.847
w₂ = log(0.114/0.266) = -0.847

u₁ = 1/(1 + exp(-0.847)) = 0.700
u₂ = 1/(1 + exp(0.847)) = 0.300

Recovered: bias = 1.2, u₁ = 0.7, u₂ = 0.3 ✓
```

---

## References

This parameterization is based on:
- **Softmax function** (multinomial logistic regression)
- **Additive log-ratio (ALR) transformation** from compositional data analysis
- **Logit/sigmoid transformations** for bounded parameter optimization