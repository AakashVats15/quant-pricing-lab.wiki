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

Absolutely — here is the same section rewritten with **Unicode math**, clean and readable directly in a GitHub Wiki (no LaTeX required).

---

## **Geometric Brownian Motion (GBM)**

The first implemented stochastic process is the **Geometric Brownian Motion**, the standard model for equity prices under the Black–Scholes framework.

---

## **Model Dynamics**

GBM follows the stochastic differential equation:

```
dSₜ = r·Sₜ·dt + σ·Sₜ·dWₜ
```

where:

- **Sₜ** — asset price at time *t*  
- **r** — risk‑free rate  
- **σ** — volatility  
- **Wₜ** — Wiener process (Brownian motion)

---

## **Discrete‑Time Simulation**

The Euler–Maruyama discretization used in the project is:

```
Sₜ₊Δₜ = Sₜ · exp( (r − ½·σ²)·Δt + σ·√Δt · Z )
```

where:

- **Δt** — time step  
- **Z** — standard normal random variable  

This formulation ensures:

- Lognormal distribution of simulated prices  
- Guaranteed positivity of the asset price  
- Full compatibility with Black–Scholes analytical formulas  

---

## **Features**

- Accepts externally supplied **Z** (enables antithetic variates)  
- Fully vectorized for efficient simulation  
- Deterministic initial value **S₀**  
- Numerically stable for both small and large time steps  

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