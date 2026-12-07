---
title: "Stable probabilistic emulation of partially observed dynamical systems"
speaker:  Matthieu Blanke
affiliation: Laboratoire de Météorologie Dynamique, ENS Paris
date: 2026-12-14 14:00
perso: https://mb-29.github.io/
location: Room B2.19, Breguet
hybrid: https://teams.microsoft.com/meet/3718549715298140?p=BCfbwXHXWfMhlodXZz
speakerdeck: 
aside: true
---


###### Abstract
Predicting the long-term behavior of partially observed dynamical systems such as the coupled atmosphere-ocean system is central to societal decision-making.
Motivated by the success of deep learning emulators in weather forecasting, data-driven climate models represent a promising approach.
However, climate emulation poses distinct challenges: models must account for unresolved fast variables introduced by unavoidable coarse-graining,
reproduce long-term statistics, and remain stable over arbitrarily long rollouts and under external perturbations.
These requirements motivate stochastic data-driven emulators, but modern generative models lack stability guarantees.
We introduce forced-dissipative stochastic interpolants, a generative framework for learning stochastic reduced dynamics.
Its architecture uses structural constraints inspired by turbulent dynamics,
which provide stability by design while retaining the flexibility of stochastic interpolants to represent complex probabilistic dynamics.
Building on the theory of Markov-chain stability, we establish a Foster--Lyapunov drift condition and prove geometric ergodicity for our emulator,
together with stability under steady external forcing.
We evaluate the framework on the two-timescale Lorenz-96 system, a prototype of partially observed multiscale turbulence.
The resulting emulator remains stable over long integrations and under finite-amplitude forcing, with accurate prediction of forced responses of both the mean and variance.

 <a href="https://arxiv.org/abs/2611.09317">https://arxiv.org/abs/2611.09317</a>

###### Bio
Je suis chercheur postdoctoral au Laboratoire de Météorologie Dynamique, avec la bourse "AI for societal impact" de Google.org,
encadré par Fabio d'Andrea et Freddy Bouchet. J'étais avant cela en postdoc à l'institut Courant de New York University, encadré Sara Shamekh et Pierre Gentine.
J'ai soutenu en 2024 une thèse à Inria Paris sous la direction de Marc Lelarge, sur les méthodes d'apprentissage profond pour les systèmes physiques.
Je suis diplômé de l'École polytechnique, de la promotion X2017.
