# **Payoffs**

Payoffs define the cash flows of financial derivatives.  
In the Quant Pricing Lab, payoffs are implemented as modular objects that operate directly on simulated price paths. This makes the framework flexible enough to handle both simple European options and more complex path‑dependent structures.

---

## **📌 Overview**

A payoff:

- Receives **full simulated paths**  
- Computes one payoff per path  
- Returns a vector of shape `(n_paths,)`  
- Works with any stochastic process  
- Integrates seamlessly with variance reduction  

This design keeps the system clean, extensible, and easy to reason about.

---

## **🧩 Payoff Interface**

All payoffs implement:

```
__call__(paths: np.ndarray) → np.ndarray
```

Where:

- `paths` has shape `(n_paths, n_steps + 1)`
- The payoff returns one value per path

This supports:

- Terminal‑only payoffs  
- Path‑dependent payoffs  
- Custom user‑defined derivatives  

---

## **📈 European Options**

European options depend only on the terminal price **Sₜ** at maturity **T**.

Let:

- **Sₜ** = terminal price  
- **K** = strike  

### **European Call**

```
payoff = max(Sₜ − K, 0)
```

### **European Put**

```
payoff = max(K − Sₜ, 0)
```

### **Characteristics**

- Uses `paths[:, −1]`  
- Fully vectorized  
- Compatible with all stochastic processes  

---

## **📊 Asian Options (Arithmetic Average)**

Asian options depend on the average price along the path.

Let:

```
A = (1/N) · Σ Sᵢ
```

where the sum runs over all time steps.

### **Asian Arithmetic Call**

```
payoff = max(A − K, 0)
```

### **Asian Arithmetic Put**

```
payoff = max(K − A, 0)
```

### **Characteristics**

- Uses the full path  
- Smoother payoff → lower variance  
- Ideal for testing path‑dependent behavior  

---

## **🧪 Testing**

Payoffs are validated through tests that check:

- Correct output shapes  
- Correct use of full paths  
- Numerical consistency  
- Compatibility with variance reduction  

This ensures payoff logic is robust and reliable.

---

## **🚀 Extending Payoffs**

The architecture makes it easy to add new derivatives.  
Future additions may include:

- Barrier options (up‑and‑out, down‑and‑in, etc.)  
- Lookback options  
- Digital (binary) options  
- Basket and spread options  
- Cliquet and ratchet structures  

To add a new payoff, simply implement:

```
__call__(paths)
```

The Monte Carlo Engine handles simulation, discounting, and variance reduction automatically.