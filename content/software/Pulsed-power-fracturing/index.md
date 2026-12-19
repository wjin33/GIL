---
title: Electro-Hydraulic Fracturing
date: 2025-06-01

authors:
- Chunhui Zhao
- Wencheng Jin

summary: Finite-element modeling of hydraulic fracture growth and proppant transport, alongside a fully coupled hydromechanical phase-field formulation for pulsed-power fracturing.

tags:
  - Current Software

# abstract:  

links:
  - name: ELK overview
    url: https://onepetro.org/ARMAUSRMS/proceedings-abstract/ARMA25/ARMA25/D021S009R002/786136

# Is this a featured talk? (true/false)
featured: false

image:
  caption: 'Image credit: C. Zhao & W. Jin'
  focal_point: Right

url_code: ''
url_slides: ''
url_video: ''

# Markdown Slides (optional).
#   Associate this talk with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides = "example-slides"` references `content/slides/example-slides.md`.
#   Otherwise, set `slides = ""`.
slides:

# Projects (optional).
#   Associate this post with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `projects = ["internal-project"]` references `content/project/deep-learning/index.md`.
#   Otherwise, set `projects = []`.
projects:
---

![Electro-hydraulic fracture simulation](result.gif)

ELK is a MOOSE-based finite-element application for electro-hydraulic fracturing. It simulates fluid-driven fracture growth with proppant transport and hydromechanically coupled pulsed-power fracture with nonlocal gradient damage.

## Hydraulic fracturing with proppant transport

ELK uses discontinuous Galerkin finite elements and cohesive segments governed by an extrinsic cohesive-zone law to model fracture opening and growth. An Eulerian–Eulerian flow model treats the carrier fluid and proppant as interacting continua and tracks proppant transport and gravitational settling inside the evolving 3D fracture. The fracture and transport solvers exchange pressure, fracture aperture, and concentration-dependent slurry properties.

Egert, Fournier, and Jin (2026), *Deep Underground Science and Engineering*. [Modeling proppant transport and settling in a 3D propagating fracture](https://onlinelibrary.wiley.com/doi/full/10.1002/dug2.70112)

## Fully coupled hydromechanical phase-field formulation

The three-dimensional phase-field formulation couples dynamic fracture growth, rock deformation, and pore-fluid flow under pulsed-power loading. Hydraulic and mechanical properties evolve with damage, allowing the model to capture feedback between fracture growth and fluid flow in saturated rock. The study compares simulated fracture patterns with laboratory observations and examines how mechanical energy is partitioned during fracture growth.

Zhao, Elbanna, Villamor-Lora, and Jin (2026), *Computer Methods in Applied Mechanics and Engineering*. [A fully coupled hydro-mechanical phase-field framework for dynamic pulsed-power fracturing in fluid-saturated rocks](https://www.sciencedirect.com/science/article/pii/S0045782526004706)
