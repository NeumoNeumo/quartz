---
id: Hamilton_Jacobi
title: "Hamilton-Jacobi equation"
aliases: []
tags:
  - quantum_mechanics
  - classical_mechanics
---

## Hamilton's principal function

Fix $(t_0, x_0)$ and define 
$$
S(t,x)=\mathcal A[\gamma_{t,x}]
=\int_{t_0}^{t}L(\gamma_{t,x}(s),\dot\gamma_{t,x}(s),s)\,ds
$$

where $\gamma_{t,x}$ is the stationary path.

Let's calculate $\frac{\partial S}{\partial x}$ and $\frac{\partial S}{\partial t}$. Move the destination from $(t,x)$ to $(t+\delta t,x+\delta x)$. Suppose the stationary path is changed from $\gamma$ to $\gamma + \delta\gamma$. We have 
$$
\begin{align*}
  \delta S & =  L \delta t + \int_{t_0}^{t_1} \left( \frac{\partial
  L}{\partial x} \overline{\delta} \gamma + \frac{\partial L}{\partial
  \dot{x}} \overline{\delta} \dot{\gamma} \right) d s\\
  & =  L \delta t + \int_{t_0}^{t_1} \left( \frac{\partial L}{\partial x} -
  \frac{d}{d s} \frac{\partial L}{\partial \dot{x}} \right) \overline{\delta}
  \gamma d s + \left[ \frac{\partial L}{\partial \dot{x}} \overline{\delta}
  \gamma \right]_{t_0}^{t_1}\\
  & = L \delta t + p \overline{\delta} \gamma = L \delta t + p (\delta x -
  \dot{x} \delta t) = - E \delta t + p \delta x
\end{align*}
$$

Therefore $dS=p\,dx-H\,dt$. By the way, the same technique is used in proving [[Noether_thm|Noether's theorem]] where both endpoints are varied whereas in the derivation above, only one endpoint is varied.




