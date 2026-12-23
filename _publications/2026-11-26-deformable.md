---
title: "Comparative Analysis of Sampling-Based Trajectory Optimization for Deformable Robots"
collection: publications
authors: 'Etienne Ménager, <b>Fabian Schramm</b>, Justin Carpentier'
permalink: /publication/2026-11-26-deformable
excerpt: 'We present a comparative analysis of sampling-based control for deformable robots without requiring differentiable dynamics, showing that structuring the search is more effective than relying solely on increasingly sophisticated distribution updates under limited rollout budgets.'
date: 2026-11-26
venue: 'arXiv preprint'
paperurl: 'https://arxiv.org/abs/2611.35846'
citation: 'Ménager, E., Schramm, F., & Carpentier, J. (2026). &quot;Comparative Analysis of Sampling-Based Trajectory Optimization for Deformable Robots.&quot; <i>arXiv:2611.35846</i>.'
doi: '10.48550/arXiv.2611.35846'
---
Soft robots exhibit high-dimensional, nonlinear dynamics and frequent contact interactions, making trajectory optimization particularly challenging when costly deformable simulations restrict the available rollout budget. We present a comparative analysis of sampling-based control for these systems without requiring differentiable dynamics. Our study considers a broad family of sampling strategies, from uninformed trajectory sampling to adaptive and locally model-informed approaches. We evaluate them on five tasks spanning stabilization, contact-mediated reaching, object interaction, high-dimensional manipulation, and dynamic motions that exploit delayed mechanical responses and elastic energy storage. Under matched rollout budgets, the analysis highlights that structuring the search is more effective than relying solely on increasingly sophisticated distribution updates. In particular, temporal action parameterizations, coarse-to-fine exploration, preservation of coherent contact modes, and locally guided proposals consistently improve performance in the low-sample regime. The resulting framework, implementation and benchmark provide a reproducible basis for evaluating sampling-based control of complex soft robotic systems.

[Download paper here](https://arxiv.org/abs/2611.35846)
