---
title: Voronoi Lattice Solver
subtitle: A rigid-body spring network solver for mixed-mode mechanical fracture and hydraulic fracturing.
date: 2026-12-19

authors:
  - Rasul Amirov

summary: A rigid-body spring network solver for mixed-mode mechanical fracture and hydraulic fracturing, with coupled rock deformation, fracture fluid flow, and contact.

tags:
  - Current Software

image:
  preview_filename: crack_views_5k.png

build:
  publishResources: false
---

Rasul Amirov develops Voronoi Lattice Solver. Both formulations represent rock as an irregular network of rigid Voronoi cells connected by springs across shared facets.

## Quasi-static mechanical solver

- **Cohesive laws on Voronoi facets** represent opening, sliding, and closure.
- **Cell strain reconstruction** uses facet displacement jumps. The solver assembles a closed-form auxiliary-stress correction directly into the global stiffness matrix.
- **Traction continuity at softening onset** is preserved by scaling the auxiliary tractions with the facet spring stiffnesses.
- **An event-driven secant scheme** uses one linear equilibrium solve per event, updates groups of eligible facets, and permits bounded displacement reversals.

## Hydromechanical solver for hydraulic fracturing

The hydromechanical solver models how injected fluid opens fractures and drives their growth. Crack paths emerge from local facet failure, allowing fractures to turn, branch, and interact.

- **Rock response and facet failure.** A spring-force correction reproduces the rock's Poisson ratio. Facets fail in tension at a normal-force threshold set by fracture toughness and in shear at a Mohr–Coulomb threshold that can account for in situ stress.
- **Fracture flow, leakoff, and contact.** Fluid moves between neighboring broken facets through cubic-law flow connections and leaks into the surrounding rock through the fracture walls. Fluid pressure opens broken facets, and reclosed facets transmit contact forces. Unfilled facets stay at the minimum allowed pressure, allowing a dry zone to form near the crack front.
- **Coupled solution and adaptive time stepping.** The solver assembles rock deformation, fluid flow, and contact in one linear system. Within each time step, it repeats the solve until the facet states stabilize. It then checks the facets for failure and retries with a shorter step if any facet exceeds its strength by more than the prescribed tolerance.

## Mixed-mode three-point bending benchmark

{{< figure src="crack_views_5k.png" id="crack-path-comparison" alt="Five Voronoi lattice models showing how damage localizes along a different crack path for each notch geometry." caption="Simulated facet damage in five three-point bending specimens (A, B, C, H45, and HCH). The A, B, C, and H45 panels overlay laser-scanned fracture surfaces and CT-derived crack paths." >}}

{{< video src="crack-growth.mp4" controls="true" >}}

The animation follows the H45 specimen, a rock beam with a notch rotated 45°. Three views track the evolving crack, and a plot compares the simulated and experimental load–deflection curves. Animation by Rasul Amirov and Wencheng Jin.
