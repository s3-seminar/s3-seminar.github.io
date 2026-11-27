---
title: "Rethinking Variance Reduction for Deep Learning: From Control Variates to Better Optimization Guarantees"
speaker: Egor Shulgin
affiliation: Mohamed bin Zayed University of Artificial Intelligence (MBZUAI)
date: 2026-11-25 14:00
perso: https://shulgin-egor.github.io/
online: https://teams.microsoft.com/meet/378520231826656?p=RPORB5CpN4fsYDpLnr
speakerdeck: 
aside: true
---


###### Abstract
Variance reduction is a classical tool for constructing more accurate estimators and accelerating stochastic optimization.
Yet its strong theoretical guarantees have not consistently translated into improvements in deep learning.
Recent optimizers such as MARS revisit this picture: scaling down a variance-reduction correction can improve training and outperform AdamW in language-model experiments.
Why can a weaker correction lead to better optimization?
In this talk, I will introduce the underlying control-variate idea and examine the distinction between reducing gradient-estimation error and improving optimization performance.
I will then show how accounting for the variation of stochastic gradients reveals regimes in which a scaled correction offers provable advantages.
The resulting analysis connects stochastic gradient descent and momentum variance reduction through a single interpolation parameter, and explains why comparisons based only on asymptotic rates can be misleading.
I will conclude with open questions about adapting the correction to the changing behavior of gradients during training.

###### Bio
Egor Shulgin is a postdoctoral researcher at Mohamed bin Zayed University of Artificial Intelligence (MBZUAI), working with Eric Moulines and Eduard Gorbunov.
He completed his PhD at King Abdullah University of Science and Technology (KAUST), advised by Peter Richtárik,
and holds a BSc in Applied Mathematics and Physics from the Moscow Institute of Physics and Technology.
His research focuses on the mathematical foundations of optimization for modern machine learning,
with an emphasis on understanding practical algorithms and narrowing the gap between theory and practice.
His interests include stochastic and distributed optimization, geometry-aware methods, and learning under privacy and security constraints.
He has also conducted research at Apple and Samsung AI Center Cambridge.
