# Least Squares & QR Decomposition — Data Science/Analytics Portfolio Project

> This project demonstrates how different linear-algebra solvers (Normal Equations, Gram–Schmidt, Householder QR) affect **regression accuracy, stability, and runtime**. It connects core numerical methods to **practical analytics**—model diagnostics, robustness under noise, and explainable reporting—exactly the skills I’d bring to a Data Scientist / Data Analyst role.

---

## 👩‍💻 Details of the project

- **Statistical modeling fluency:** Ordinary Least Squares framed as a **least-squares optimization** problem, with residual diagnosis and error analysis.
- **Numerical reliability:** Comparison of solvers and their stability on **ill-conditioned** data; interpretation of condition numbers and orthogonality checks.
- **Analyst mindset:** Clear reporting of assumptions, limitations, and trade-offs; reproducible experiments and tidy structure.
- **Tooling you use:** NumPy/SciPy, Jupyter, Matplotlib; optional pytest for unit tests and simple benchmarking with `%timeit`.
- **Communication:** Executive-style summary cells and visuals to explain *why* a specific method (e.g., Householder QR) is preferred in production.

---

## 🔎 Problem framing (business context)

Many analytics workflows reduce to **linear regression**. Seemingly minor choices (solver, scaling, conditioning) can change **forecast accuracy**, **confidence in insights**, and **runtime** at scale. This project shows how to select robust methods and communicate those trade-offs to stakeholders.

---

## 📈 What the notebook does

- Formulates $\\min\\limits_{x} \\lVert Ax-b \\rVert_2$ with **full-rank** and **rank-deficient** cases.
- Solves using multiple approaches:  
  **Normal Equations** (Cholesky), **QR (CGS/MGS)**, **QR (Householder)**, and `numpy.linalg.lstsq`.
- Evaluates **solution error**, **residual norm**, **orthogonality** ($\\lVert Q^\\top Q-I\\rVert_2$), **conditioning**, and **runtime**.
- Runs synthetic experiments with **noise** and **ill-conditioning** to stress-test methods.
- Includes guidance on when to prefer **SVD** for rank-deficient or high-risk settings.

> **Key takeaway:** For real-world analytics on noisy data, **Householder QR (or SVD)** offers the best stability. Normal equations are fastest but can mislead under poor conditioning.

---

## 🧠 Skills demonstrated

- Linear regression, least-squares optimization
- Numerical linear algebra (QR variants, Cholesky)
- Error/diagnostic metrics & interpretation
- Experiment design, benchmarking, and visualization
- Reproducible research in Python/Jupyter

## 📊 Results snapshot

- Stability: Householder QR maintained $\lVert Q^\top Q-I\rVert_2 < 10^{-12}$ where CGS drifted to $10^{-6}$ under ill-conditioning.
- Accuracy: Residual norms comparable across stable solvers; normal equations degraded under high condition numbers.
- Runtime: Normal equations fastest on small/medium problems; Householder competitive on tall-skinny matrices.

---
