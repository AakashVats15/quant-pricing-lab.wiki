# **Variance Reduction**

Variance reduction techniques improve the efficiency and accuracy of Monte Carlo simulations by reducing the noise in the estimator without increasing the number of simulated paths.  
In the Quant Pricing Lab, variance reduction is implemented as modular components that plug directly into the Monte Carlo Engine.

This page explains the architecture, the techniques currently implemented, and how they integrate with the simulation workflow.

---

## **📌 Overview**

Monte Carlo estimators converge at a rate of:

```
error ∝ 1 / √N
```

Variance reduction techniques aim to **reduce the constant factor**, allowing the same accuracy with fewer paths.

The framework currently supports:

- **Antithetic Variates**  
- **Control Variates**

Both techniques are validated through unit tests to ensure they behave as expected.

---

## **🧩 Architecture**

All variance reduction modules implement:

```
apply(payoffs, paths, T, r) → adjusted_payoffs
```

Where:

- `payoffs` are **undiscounted** pathwise payoffs  
- `paths` are the full simulated paths  
- The method returns adjusted payoffs, still **undiscounted**  
- The Monte Carlo Engine handles discounting afterward  

This design keeps the math correct and the engine clean.

---

# **1. Antithetic Variates**

Antithetic variates reduce variance by pairing each random draw **Z** with its negative **−Z**.

### **Idea**

If a payoff function is reasonably smooth, then:

```
Y(Z) and Y(−Z)
```

tend to move in opposite directions.  
Averaging them reduces variance.

### **Construction**

For each path:

- Generate a normal increment **Z**
- Generate its antithetic counterpart **−Z**
- Simulate two paths
- Compute two payoffs
- Average them:

```
Yₐ = ½ · (Y(Z) + Y(−Z))
```

### **Benefits**

- Simple to implement  
- Works well for monotonic payoffs (e.g., European calls/puts)  
- Zero additional computational cost  

### **Requirements**

The stochastic process must support externally supplied normal increments **Z**.  
The GBM implementation in this project supports this.

---

# **2. Control Variates**

Control variates reduce variance by exploiting correlation between the payoff and a variable with a **known expectation**.

### **Idea**

Let:

- **Y** = discounted payoff  
- **X** = control variate  
- **E[X]** = known expectation  

Construct the adjusted estimator:

```
Y_cv = Y − b · (X − E[X])
```

where:

```
b = Cov(Y, X) / Var(X)
```

If **X** is strongly correlated with **Y**, variance drops significantly.

---

## **Control Variate Used in This Project**

For European options, the natural control variate is the **terminal price Sₜ**.

### **Why Sₜ?**

- Strongly correlated with the payoff  
- Expectation is known exactly:

```
E[Sₜ] = S₀ · e^(r·T)
```

### **Estimator**

```
Y_cv = Y − b · (Sₜ − S₀·e^(r·T))
```

This dramatically reduces variance for European calls and puts.

---

## **🧪 Testing**

Variance reduction modules are validated through tests that check:

- Correct integration with the Monte Carlo Engine  
- Antithetic variates reduce variance across repeated runs  
- Control variates improve accuracy relative to Black–Scholes  
- No bias is introduced  

These tests ensure numerical stability and correctness.

---