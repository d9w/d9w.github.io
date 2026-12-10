---
title: Camilo De La Torre's thesis defense
author: Dennis G. Wilson
date: '2026-12-08'
tags:
  - defense
  - personal
---

On December 8th 2026, [Camilo De La
Torre](https://scholar.google.com/citations?user=b7ZpuzkAAAAJ) successfully
defended his PhD, entitled "Extending Genetic Programming for Interpretable and
Performant Machine Learning" (abstract below). I co-advised this thesis at the
Université Toulouse Capitole with Sylvain Cussat-Blanc and Hervé Luga. Much of
the work on trustworthy AI starts from a performant black-box model and tries to
explain it afterwards; Camilo took the other road, making transparent models
perform better. To do so, he created [MAGE](https://github.com/camilodlt/MAGE.jl),
a typed extension of Cartesian Genetic Programming that evolves programs mixing
images, masks, vectors, and scalars. His evolved programs play Atari games from
pixels, classify lymph node tissue as accurately as a ResNet while remaining
readable by domain experts, and, by distilling the features of a neural network,
come within a few points of deep networks on multiclass biomedical image
classification. This work received a Best Paper award at GECCO, the Outstanding
Student Award at EvoStar, and a Humies bronze medal, among other distinctions.
We're very happy that Camilo is staying on as a postdoc in the BEAM team at UT
Capitole, and I hope even more great things will come from him.

## Extending Genetic Programming for Interpretable and Performant Machine Learning

This thesis investigates how Genetic Programming (GP) can be strengthened as an
alternative to conventional machine learning approaches while preserving the
properties that make symbolic models attractive for trustworthy AI, including
transparency, robustness, and direct inspectability. The work focuses on
Cartesian Genetic Programming (CGP) and introduces Multimodal Adaptive Graph
Evolution (MAGE), a typed graph-based evolutionary algorithm designed to
synthesize programs that operate across heterogeneous data modalities.

The motivation for this work lies in a central limitation of contemporary
machine learning. While deep learning approaches have achieved remarkable
performance on high-dimensional tasks, their models often remain opaque,
difficult to audit, and vulnerable to perturbations or distribution shifts.
Recently, the explainable AI (XAI) community has made substantial progress
toward explaining such systems, but explanations of highly complex models can
remain difficult to validate and act upon. This thesis addresses the same need
for understandable machine learning from a different direction, by strengthening
GP as an inherently interpretable white-box approach whose models are executable
programs that can be examined directly.

The first contribution is the design of MAGE, which extends Mixed-Type CGP
(MT-CGP) through a typed multi-chromosome representation. This representation
allows programs to combine operations over different data types while
preserving type safety and reducing the effective search space. On multimodal
program synthesis benchmarks, MAGE improves over its GP predecessor in both
performance and convergence speed. The thesis further analyzes MAGE search
behavior using Search Trajectory Networks and studies additional evolutionary
mechanisms, including chromosome-level crossover, to better understand how
typed graph evolution can be made more effective.

The second contribution demonstrates that MAGE can synthesize inherently
interpretable visual control policies. In vision-based control, policies must
transform image observations into actions, a setting usually dominated by deep
reinforcement learning. MAGE instead evolves compact image-processing programs
that produce action scores directly. Experiments on Atari environments show
that such policies can achieve competitive and, in some cases, superhuman
behavior while remaining interpretable at the level of the actual computation.
This distinguishes MAGE policies from post hoc visual explanation methods such
as saliency maps, which can indicate influential image regions but do not
reveal the decision mechanism itself. In safety-critical control, this form of
direct inspectability is valuable for debugging, validation, human oversight,
and trust.

The third contribution applies MAGE to histopathology image classification.
The thesis shows that evolved MAGE programs can perform binary classification
at a level comparable to classical deep vision models while remaining explicit
image-processing programs. These programs were inspected with domain experts,
allowing their computations to be assessed from a biomedical perspective. The
work also evaluates robustness under perturbations relevant to biomedical
imaging. It shows that diversity among high-performing evolved programs enables
the selection of robust pipelines, which outperform standard neural baselines,
including 1-Lipschitz networks in some settings, and remain competitive with
foundation-model baselines under selected perturbations.

The final contribution extends MAGE to multiclass image classification through
a neuro-symbolic evolutionary approach. Neural models guide symbolic synthesis,
allowing learned latent representations to be approximated by executable MAGE
programs. These programs are then recombined to recover most of the predictive
performance of the neural teacher. This frames GP not as separate from deep
learning, but as a way to extract white-box classifiers from neural
representations. The same framework also supports automated,
stakeholder-dependent interpretability. Since evolved populations contain
multiple performant symbolic solutions, LLMs can serve as scalable proxies for
estimating which programs are more interpretable for different audiences,
including machine learning researchers, clinicians, and patients. The resulting
interpretability–performance frontiers differ across stakeholders, showing that
interpretability is not universal but depends on the knowledge and constraints
of those expected to understand the model.

Overall, the thesis shows that GP can become a competitive approach for machine
learning tasks without giving up its symbolic nature. MAGE adapts graph-based
program synthesis to multimodal data. Its applications to visual control and
biomedical image classification show that evolved programs can combine
performance, transparency, and robustness. Neural guidance further extends this
approach to more complex classification settings, where symbolic programs
recover much of the predictive power of neural representations while remaining
inspectable. A central outcome of this progression is that interpretability no
longer appears as a fixed constraint imposed at the expense of performance.
Instead, evolved populations provide a range of candidate models, which can be
analyzed and combined, allowing the desired balance between accuracy,
robustness, and interpretability to be selected according to the needs of the
intended users.
