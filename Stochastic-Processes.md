# **Stochastic Processes**

Stochastic processes form the foundation of all simulations in the Quant Pricing Lab.  
They describe how asset prices evolve over time and provide the mathematical backbone for Monte Carlo pricing, risk modeling, and quantitative research.

This page explains the architecture, design philosophy, and current implementation of stochastic processes within the project.

---

## **📌 Overview**

A *stochastic process* defines the probabilistic evolution of an asset price.  
In this framework, each process:

- Implements a consistent interface  
- Generates full price paths  
- Accepts optional externally supplied randomness (e.g., for antithetic variates)  
- Can be plugged directly into the Monte Carlo Engine  

The design is intentionally modular so that new models can be added without modifying the engine or payoff code.

---

## **🧩 Architecture**

All stochastic processes inherit from a common interface:

```
StochasticProcess
└── simulate_paths(n_paths, n_steps, T, Z=None)
```

### **Key Responsibilities**

- Generate price paths of shape `(n_paths, n_steps + 1)`
- Support externally supplied normal increments `Z`
- Remain model‑agnostic with respect to payoffs and variance reduction

This separation of concerns keeps the codebase clean and extensible.

---

## **📈 Geometric Brownian Motion (GBM)**

The first implemented process is the **Geometric Brownian Motion**, the standard model for equity prices under the Black–Scholes framework.

### **Model Dynamics**

GBM follows the stochastic differential equation:

\[
dS_t = r S_t\, dt + \sigma S_t\, dW_t
\]

where:

- \( S_t \) is the asset price  
- \( r \) is the risk‑free rate  
- \( \sigma \) is volatility  
- \( W_t \) is a Wiener process  

### **Discrete-Time Simulation**

The discretized update rule is:

\[
S_{t+\Delta t} = S_t \exp\left( (r - \tfrac{1}{2}\sigma^2)\Delta t + \sigma \sqrt{\Delta t}\, Z \right)
\]

This formulation ensures:

- Lognormal distribution of prices  
- Positivity of the asset price  
- Compatibility with analytical Black–Scholes formulas  

### **Features**

- Supports externally supplied `Z` for antithetic variates  
- Efficient vectorized implementation  
- Deterministic initial value \( S_0 \)  
- Stable for small and large time steps  

---

## **🧪 Testing**

The stochastic process module is validated through tests that check:

- Path shape and dimensionality  
- Distributional properties of increments  
- Consistency with analytical expectations  
- Compatibility with variance reduction techniques  

These tests ensure that the simulation layer is reliable and mathematically sound.

---

## **🚀 Extending the Framework**

The architecture is designed to support additional stochastic models, such as:

- **Heston** (stochastic volatility)  
- **SABR**  
- **Variance Gamma**  
- **Jump‑diffusion models**  
- **Multi‑asset correlated processes**  

Adding a new model requires implementing only one method:

```
simulate_paths(n_paths, n_steps, T, Z=None)
```

The rest of the framework (payoffs, engine, variance reduction) works automatically.