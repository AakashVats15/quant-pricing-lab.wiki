# **Quant Pricing Lab**

Welcome to the **Quant Pricing Lab**, a modular and educational framework for quantitative finance, Monte Carlo simulation, and derivatives pricing.  
This project is built with clarity, extensibility, and correctness in mind — ideal for learning, experimenting, and building real quant models.

---

## **📌 Overview**

The Quant Pricing Lab provides a structured environment for:

- Stochastic process simulation  
- Monte Carlo pricing  
- Path‑dependent and path‑independent payoffs  
- Variance reduction techniques  
- Analytical benchmarks (Black–Scholes)  
- A comprehensive test suite  

The goal is to bridge theory and implementation through clean, production‑style Python code.

---

## **📁 Project Structure**

```
quant-pricing-lab/
│
├── core/
│   ├── stochastic_process.py
│   ├── utils.py
│   └── ...
│
├── models/
│   ├── gbm.py
│   ├── payoffs.py
│   ├── black_scholes.py
│   └── ...
│
├── monte_carlo/
│   ├── engine.py
│   ├── variance_reduction.py
│   └── ...
│
└── tests/
    ├── test_black_scholes.py
    ├── test_monte_carlo.py
    ├── test_variance_reduction.py
    └── ...
```

---

## **✨ Key Features**

### **Monte Carlo Engine**
A reusable, modular engine that supports any stochastic process and any payoff structure.

### **Stochastic Processes**
- Geometric Brownian Motion (GBM)  
- Extensible architecture for adding more models

### **Payoffs**
- European Call & Put  
- Asian Arithmetic Average Call & Put  
- Designed to accept full paths for path‑dependent pricing

### **Variance Reduction**
- Antithetic Variates  
- Control Variates (using terminal price as control)  
- Fully validated through unit tests

### **Analytical Benchmarks**
- Black–Scholes closed‑form pricing for calls and puts  
- Used to validate Monte Carlo accuracy

---

## **🧪 Testing**

The project includes a robust suite of tests covering:

- Path generation  
- Monte Carlo pricing  
- Variance reduction effectiveness  
- Payoff correctness  
- Analytical vs. numerical consistency  

This ensures reliability and mathematical soundness.

---

## **🚀 Roadmap**

Planned enhancements:

- Additional stochastic processes (Heston, SABR, Variance Gamma)  
- Quasi–Monte Carlo (Sobol sequences)  
- Stratified sampling  
- Greeks via pathwise and likelihood ratio methods  
- Barrier, lookback, and digital options  
- Calibration tools  

---

## **📚 Wiki Contents**

- **Home**
- **Getting Started**  
- **Monte Carlo Engine**  
- **Stochastic Processes**  
- **Payoffs**  
- **Variance Reduction**  
- **Testing & Validation**  
- **Roadmap**  