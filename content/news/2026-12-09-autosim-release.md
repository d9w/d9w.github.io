---
title: AutoSim
author: Dennis G. Wilson
date: '2026-12-09'
tags:
  - personal
---

At Sakana AI, we have released AutoSim, an agentic method to write simulators from data.

Blog: https://lnkd.in/gB5GsWnn
Preprint: https://lnkd.in/gSmhEj5J
Code: https://lnkd.in/gykgcQSR

Scientists rely on numerical simulators to understand physical systems, from climate and oceans to astrophysics and fluid flows, yet writing and calibrating those solvers takes months. AutoSim applies coding agents directly to this workflow through programmatic regression: agents propose complete simulation programs in Python or Julia, run them in a held-out evaluator, inspect residuals and domain metrics, and iteratively revise equations, boundary conditions, discretizations, and fitted parameters together. Every version, diff, evaluation score, and analysis is stored in a local knowledge base so domain experts can read, verify, edit, and steer the search.

Across 20 physical datasets spanning PDE benchmarks, constructed systems, and real laboratory flow recordings, AutoSim achieved the lowest median error at the final rollout step on 9 of 20 datasets among eight compared methods, showing that long-horizon accuracy and human-readable code go together.

AutoSim's inner-workings and interface were shaped by interviews with domain scientists and designed to directly integrate into existing scientific workflows around modeling physical systems. I am excited to see what people will do with it!

