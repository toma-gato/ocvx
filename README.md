# Gradient Descent Benchmarking

## Overview
This project explores and benchmarks various iterative descent methods for optimization.  
The work was carried out as part of the **OCVX1 course** and focuses on the sensitivity of gradient-based algorithms to hyperparameters, stopping criteria, and initialization conditions.  

The implementation is done using **Jupyter Notebooks**, and the final analysis is presented in a structured **PDF report**.

---

## Objectives
- Implement iterative descent methods covered in the course.
- Benchmark their performance on different convex and non-convex test functions.
- Analyze the sensitivity of algorithms to:
  - Hyperparameters (step size, Armijo parameters, etc.)
  - Stopping criteria and tolerances
  - Initialization conditions
- Compare theoretical predictions with empirical results.

---

## Implemented Methods
- **Gradient Descent** (constant step size, Armijo rule)  
- **Conjugate Gradient** (Fletcher-Reeves, Polak-Ribière, with/without restart)  
- **Stopping Criteria**:
  - Gradient norm
  - Position difference
  - Function value difference  

Additional acceleration methods (Momentum, Nesterov, Adagrad, Newton-type methods) can also be extended.

---

## Benchmarks Conducted
Three main benchmarks were carried out:

1. **Comparison of Fletcher-Reeves vs Polak-Ribière**  
   - Applied to non-convex test functions (Rastrigin, Ackley, Rosenbrock, etc.)  
   - Analysis of convergence speed, reliability, and impact of restarts.  

2. **Influence of Stopping Criteria**  
   - Tested on convex and non-convex functions (Sphere, Booth, Rosenbrock, Himmelblau, etc.)  
   - Compared convergence speed and accuracy across different criteria (‖∇f‖, Δx, Δf).  

3. **Influence of Armijo Hyperparameters**  
   - Studied the role of parameter `α` in the line search.  
   - Benchmarked convergence behavior on convex functions (Quadratic, Huber, L2+L1).  

Each benchmark includes both **plots** (iterations, success rates, convergence curves) and **interpretations**.

---

## Usage

### Launch Jupyter Notebook:

```bash
jupyter notebook
```

### Run the desired notebook.

---

## Results Summary

- **Fletcher-Reeves** is more stable in narrow valleys (e.g. Rosenbrock).
- **Polak-Ribière** converges faster on multi-modal functions but is less reliable.
- **Restarting** improves robustness significantly.
- **Stopping** criterion choice strongly impacts iteration count, especially for strict tolerances.
- **Armijo parameter tuning** influences convergence speed vs. stability trade-off.

---

## Authors

- Thomas Galateau - Benchmark 1 (Conjugate Gradient Comparison)
- Nathan Sue - Benchmark 2 (Stopping Criteria)
- Jules-Victor Lépinay - Benchmark 3 (Armijo Hyperparameters)
