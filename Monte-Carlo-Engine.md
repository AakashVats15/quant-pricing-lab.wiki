# **Monte Carlo Engine**

The **Monte Carlo Engine** is the core component of the Quant Pricing Lab.  
It provides a modular, extensible framework for simulating asset price paths and computing option prices under a wide range of stochastic models and payoff structures.

This page explains how the engine works, how it interacts with stochastic processes and payoffs, and how variance reduction techniques integrate seamlessly into the workflow.

---

## **📌 Overview**

The Monte Carlo Engine is designed around three principles:

1. **Modularity** — any stochastic process, any payoff  
2. **Transparency** — clear separation of simulation, payoff evaluation, and discounting  
3. **Extensibility** — variance reduction, pathwise analysis, exotic payoffs, and more

It acts as the “orchestrator” that ties together:

- A **stochastic process** (e.g., GBM)  
- A **payoff** (European, Asian, etc.)  
- Optional **variance reduction** (Antithetic, Control Variates)

---

## **🧩 Engine Architecture**

The engine exposes three main methods:

### **1. `simulate()`**
Generates full price paths using the underlying stochastic process.

```python
paths = engine.simulate(n_paths, n_steps, T)
```

Returns an array of shape:

```
(n_paths, n_steps + 1)
```

### **2. `price()`**
Computes the discounted Monte Carlo estimate of the payoff.

```python
price = engine.price(n_paths, n_steps, T)
```

Steps performed internally:

1. Simulate paths  
2. Evaluate payoff on full paths  
3. Apply variance reduction (if enabled)  
4. Discount payoffs  
5. Return the mean  

### **3. `pathwise()`**
Returns discounted payoffs for each path individually.

Useful for:

- diagnostics  
- plotting distributions  
- debugging payoff behavior  
- computing Greeks via pathwise estimators  

---

## **⚙️ How the Engine Interacts with Other Components**

### **Stochastic Process**
The engine delegates path generation to a `StochasticProcess` implementation.

Example: GBM provides:

```python
simulate_paths(n_paths, n_steps, T, Z=None)
```

The engine may optionally pass a pre‑generated `Z` matrix (e.g., for antithetic variates).

---

### **Payoff**
Payoffs receive **full paths**, not just terminal prices.

This allows:

- European options → use `paths[:, -1]`
- Asian options → use averages along the path
- Exotic options → barriers, lookbacks, digitals, etc.

---

### **Variance Reduction**
Variance reduction modules implement:

```python
apply(payoffs, paths, T, r)
```

The engine applies them **before discounting**, ensuring mathematical correctness.

Supported techniques:

- **Antithetic Variates**  
- **Control Variates** (using terminal price as control)

---

## **📐 Example Usage**

### **Pricing a European Call**

```python
model = GBM(S0=100, r=0.05, sigma=0.2)
payoff = EuropeanCall(K=100)
engine = MonteCarloEngine(model=model, payoff=payoff, r=0.05)

price = engine.price(n_paths=20000, n_steps=50, T=1.0)
```

### **Using Variance Reduction**

```python
vr = Antithetic()
engine = MonteCarloEngine(model=model, payoff=payoff, r=0.05, vr=vr)

price = engine.price(n_paths=20000, n_steps=50, T=1.0)
```

---

## **🧪 Testing & Validation**

The engine is validated through:

- Path shape and distribution tests  
- Pricing accuracy vs. Black–Scholes  
- Variance reduction effectiveness  
- Pathwise payoff consistency  

These tests ensure numerical stability and correctness across models and payoffs.

---

## **🚀 Future Extensions**

Planned enhancements include:

- Quasi–Monte Carlo (Sobol sequences)  
- Stratified sampling  
- Multi‑asset Monte Carlo  
- Greeks via pathwise and likelihood ratio methods  
- Parallelized simulation backends  

---