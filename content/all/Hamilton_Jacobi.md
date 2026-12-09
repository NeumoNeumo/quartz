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

Let's calculate $\frac{\partial S}{\partial x}$ and $\frac{\partial S}{\partial t}$.

**Solution 1**: Move the destination from $(t,x)$ to $(t+\delta t,x+\delta x)$. Suppose the stationary path is changed from $\gamma$ to $\gamma + \delta\gamma$. We have 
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

Therefore $dS=p\,dx-H\,dt$. 

**Solution 2**: Define the Poincare-Cartan 1-form as $\theta=p\,dx-H\,dt$. Along the physical path, $\theta=p\dot x\,dt-H\,dt=L\,dt$. Let the stationary path from $(t_0,x_0)$ to $(t_1, x_1)$ be $P_0$, the stationary path from $(t_0,x_0)$ to $(t_1+\delta t, x_1 + \delta x)$ be $P_1$ and the path from $(t_1+\delta t, x_1 + \delta x)$ to $(t_1, x_1)$ be $P_2$. Let $\Sigma$ be the surface spaned by $\gamma_{t,x}$ when $(t,x)$ moves along $P_3$

Let $X=\frac{\partial}{\partial t} +\frac{\partial H}{\partial p}\frac{\partial}{\partial x} -\frac{\partial H}{\partial x}\frac{\partial}{\partial p}$ denote the tangent vector field of the Hamiltonian flow in the extended phase space. We can verify that $\iota_Xd\theta=0$. According to the Stokes theorem, $\oint_{\partial\Sigma}\theta =\int_\Sigma d\theta =0$. Therefore $(t+\delta t,x+\delta x)-S(t,x) =-\int_{P_2}\theta = p\,\delta x-H\,\delta t$.

**Solution 3**: According to Cartan's formula, we have

$$
\begin{align*}
  \delta S & = \int_{\gamma} \mathcal{L}_Y \theta\\
  & = \int_{\gamma} \iota_Y d \theta + \int_{\gamma} d (\iota_Y \theta)\\
  & = \int_{t_0}^{t_1} d \theta (Y, \dot{\gamma})  \hspace{0.17em} d t +
  [\theta (Y)]_{t_0}^{t_1}
\end{align*}
$$

> [!info]
> There is a beautiful formula $$d\theta=(dp+H_q\,dt)\wedge(dq-H_p\,dt)$$.

> [!info]
> $\ker(d\theta_H)_x =\{X\in T_xM:\ d\theta_H(X,Y)=0,\ \forall Y\in T_xM\}$ is 1-dimensional. These subspaces constitute the *characteristic line field*.


**Remark**: The approach used in each of these three solutions can also be applied to derive the Hamilton's canonical equations and prove [[Noether_thm|Noether's theorem]] where both endpoints are varied -- in the derivation above, only one endpoint is varied.


