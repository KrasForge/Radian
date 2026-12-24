---
type: concept
title: "Materials, stiffness and anisotropy"
description: "How a membrane becomes a plate, what each MATERIAL code changes, and how stiffness lowers the stability limit."
tags: ["physics", "materials", "stiffness"]
verified:
  - by: openwiki/0.11.0
    at: 2026-12-24T00:25:54.175Z
sources:
  - id: openwiki-source-080a33c409e5c5e6c5c612e8
    resource: repo://src/rtl/physical_pkg.vhd
generated: { by: "claude-code", at: "2026-12-24T00:25:54.175Z" }
---

# Materials, stiffness and anisotropy

## Stiffness

A membrane pulls back because it is under tension. A plate also resists bending. That adds a term with the fourth
derivative, $-\kappa^2 \nabla^4 u$. High frequencies then travel faster, the overtones move up, and the sound becomes that of
a bar or a bell.

On the grid, the term needs 13 points: the node, its 4 neighbours, 4 diagonals, and 4 nodes two steps away:

```text
20·centre − 8·(N+S+E+W) + 2·(diagonals) + (two steps away)
```

It is built from shifts and additions, so it needs no extra DSP block. STIFFNESS is a byte in register 5:
`mu2 = STIFFNESS / 4096`. Zero switches the term off exactly.

### Stability

With stiffness, the limit is

$$(g_x + g_y) + 16\,\mu_2 \le 1$$

A stiffer surface must have a lower wave speed. The hardware does this for you: it lowers the ceiling to
`min(gamma2_max, 0.5 − STIFFNESS/512)`. A test at the highest stiffness checks it.

The upper range costs pitch. At STIFFNESS 255 the ceiling is about 0.002, so higher notes can no longer reach the wave
speed they need.

## Anisotropy (ANISO)

ANISO is a number from -8 to +7. It moves wave speed from one axis to the other, like an oval drum or the grain of wood. The
sum of both axes stays the same, so stability does not change.

## Rim

RIM goes from a fixed edge (0) to a free edge (255). With 0, the boundary bit of the preset decides.

## Material

MATERIAL sets several values together:

| Code | Material | Offset on ANISO |
| --- | --- | --- |
| 0 | neutral | 0 |
| 1 | membrane | 0 |
| 2 | wood | +2 |
| 3 | metal | -3 |
| 4 | glass | +5 |

It also changes the loss of high frequencies, the amount of chaos, and which [strike](exciters.md) AUTO selects.

## Only studied: different values across the surface

`model/VarMesh2D.m` gives each node its own values, for example a damped rim. In the study the damped rim cut the decay from
693 to 214 ms. **The hardware cannot do this yet**; all nodes of a voice share their coefficients. On the
[time-multiplexed grid](timing_budget.md) it would be cheap: a small memory, read with the node's own index. Each node would
have to respect the stability limit itself.
