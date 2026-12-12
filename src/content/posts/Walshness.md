---
title: "Walshness"
published: 2026-12-12
draft: true
---

For a wavefunction defined on Qubit space $\otimes^n\{\ket{0},\ket{1}\}$,the Walsh-Hardamard transformation is defined by
$$
\hat{\psi}(r)=\frac{1}{2^n}\sum_{s}(-1)^{r\cdot s}\psi(s)
$$
The Walsh spectrum is defined by
$$
p(r)=\frac{|\hat{\psi}(r)|^2}{\sum |\hat{\psi}|^2}
$$
Define the basis Walshness as
$$
W_S[\ket{\psi}]=\frac{1}{\alpha}log E_{p(r)}[e^{\alpha |r|_1}]
$$
