# **Testing & Validation**

Testing and validation are essential components of the Quant Pricing Lab.  
Because Monte Carlo methods involve randomness and numerical approximation, a rigorous test suite ensures that:

- stochastic processes behave as expected  
- payoffs compute correct values  
- variance reduction techniques actually reduce variance  
- Monte Carlo prices converge toward analytical benchmarks  

This page outlines the testing philosophy, the types of tests included, and what each test validates.

---

## **📌 Testing Philosophy**

The project follows a few core principles:

### **1. Deterministic Structure, Stochastic Behavior**
Even though Monte Carlo simulations are random, the *structure* of the output must always be correct:

- correct shapes  
- correct types  
- correct numerical ranges  
- correct relationships between variables  

### **2. Analytical Benchmarks Where Possible**
Whenever a closed‑form solution exists (e.g., Black–Scholes), Monte Carlo results are validated against it.

### **3. Statistical Validation**
Variance reduction techniques are tested using repeated runs to ensure:

- lower variance (antithetic variates)  
- lower bias and error (control variates)  

### **4. Modular Testing**
Each module is tested independently:

- stochastic processes  
- payoffs  
- Monte Carlo engine  
- variance reduction  

This ensures that failures are easy to diagnose.

---

# **🧪 Test Categories**

## **1. Stochastic Process Tests**

These tests validate:

- correct path shapes  
- correct initial value **S₀**  
- positivity of GBM paths  
- distributional properties of increments  
- compatibility with externally supplied **Z** (for antithetic variates)

Example checks:

```
paths.shape == (n_paths, n_steps + 1)
paths[:, 0] == S₀
min(paths) > 0
```

---

## **2. Payoff Tests**

Payoff tests ensure:

- correct handling of full paths  
- correct terminal extraction for European options  
- correct averaging for Asian options  
- correct vectorized output shape  

Examples:

- European call payoff is zero when **Sₜ ≤ K**  
- Asian payoff uses arithmetic mean  
- Output length equals number of paths  

---

## **3. Monte Carlo Engine Tests**

These tests validate:

- correct integration of simulation, payoff, and discounting  
- correct pricing of European options  
- convergence toward Black–Scholes as **N → large**  
- correct behavior of `pathwise()`  

Example:

```
| MC_price − BS_price | < tolerance
```

---

## **4. Variance Reduction Tests**

Variance reduction is validated through repeated Monte Carlo runs.

### **Antithetic Variates**

Test ensures:

```
Var(antithetic prices) < Var(plain MC prices)
```

### **Control Variates**

Test ensures:

```
| MC_cv − BS_price | < | MC_plain − BS_price |
```

These tests confirm that variance reduction is implemented correctly and improves estimator quality.

---

# **📈 Example: Control Variate Validation**

Let:

- **Y** = discounted payoff  
- **X** = terminal price  
- **E[X] = S₀ · e^(r·T)**  

The adjusted estimator is:

```
Y_cv = Y − b · (X − E[X])
```

Tests verify that:

- **b** is computed correctly  
- the estimator remains unbiased  
- error decreases relative to plain Monte Carlo  

---

# **🧩 Continuous Integration (Optional)**

The test suite is designed to be compatible with:

- GitHub Actions  
- pytest  
- coverage tools  

This allows automated validation on every commit.