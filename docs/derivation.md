---
type: concept
title: "The equation and its stability"
description: "How the wave equation becomes one update per node, and why the clamp at 0.451 keeps it stable."
tags: ["physics", "fdtd", "stability", "cfl"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:25:54.175Z
sources:
  - id: openwiki-source-21c15669e135711329baddfc
    resource: repo://src/rtl/fdtd_pkg.vhd
  - id: openwiki-source-a101d44e659adbbf8f4d8886
    resource: repo://src/rtl/node_element.vhd
  - id: openwiki-source-f7782ceacfb46c9058e54a43
    resource: repo://src/rtl/poly_voices.vhd
generated: { by: "claude-code", at: "2026-12-24T00:25:54.175Z" }
---

# The equation and its stability

## From the surface to one node

A damped membrane follows

$$\frac{\partial^2 u}{\partial t^2} = c^2 \nabla^2 u - 2\sigma \frac{\partial u}{\partial t}$$

where $u$ is the displacement, $c$ the wave speed and $\sigma$ the damping. Replace the derivatives by differences, with
time step $k$ and grid distance $h$, and solve for the next value:

$$u^{n+1} = a_0\left[\,2u^n - s\,u^{n-1} + \gamma^2\,(u_N + u_S + u_E + u_W - 4u^n)\right]$$

| Symbol | In the code | Meaning |
| --- | --- | --- |
| $\gamma^2 = (ck/h)^2$ | `gamma2` | wave speed on the grid; sets the pitch |
| $a_0 = 1/(1+\sigma k)$ | `a0` | damping |
| $s = 1-\sigma k$ | `sigk1` | damping |

The coefficients are computed before the grid needs them, so no node has to divide.

The edge is **fixed** (outside the grid the value is zero) or **free** (the edge mirrors). A free edge lets the whole surface
drift, so musical strikes on a free surface are balanced to avoid that.

## The non-linear part

In a real gong, a hard strike stretches the metal and makes it stiffer. Radian does this per node and per step:

$$\gamma^2_{local} = \mathrm{clamp}(\gamma^2 + \alpha u^2,\ 0,\ \gamma^2_{max})$$

$\alpha$ is the [CHAOS](chaos_characterization.md) control. With $\alpha = 0$ the update is linear.

## Why there is a limit

Put a wave $\xi^n e^{i(\theta_x i + \theta_y j)}$ into the undamped scheme. It gives

$$\xi^2 - (2 - 4\gamma^2 s)\,\xi + 1 = 0, \qquad s = \sin^2\tfrac{\theta_x}{2} + \sin^2\tfrac{\theta_y}{2} \in [0, 2]$$

The two solutions stay on the unit circle only if $\gamma^2 s \le 1$. The worst wave is the checkerboard pattern with
$s = 2$. So the scheme is stable only for

$$\gamma^2 \le \tfrac12$$

Above it, the checkerboard grows exponentially: the grid does not just sound bad, it diverges. Damping pulls the solutions
inside the circle, so it never makes a stable grid unstable.

`model/stability_study.m` found the same limit by trying: stable up to 0.501, divergent from 0.510.

## Why the clamp is at 0.451

$\alpha u^2$ pushes towards the limit exactly when the strike is loudest. The clamp sits 10 % below the measured limit.
**Do not raise `gamma2_max` to 0.5 or more**: then the clamp no longer protects. A stiff surface needs a lower limit, which
the hardware sets [by itself](materials_stiffness.md#stability).

The clamp keeps the scheme stable. Clipping is a separate protection: a value that is too large
[saturates](fixed_point_analysis.md) and does not wrap around.
