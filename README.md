# Optimisation sous contrainte / Constrained Optimization

##  Présentation (FR)

Ce dépôt contient un travail sur la **recherche du minimiseur d’une fonction sous contrainte**.

Dans un premier temps, nous vérifions les **conditions théoriques** favorables à l’existence d’un minimum, telles que la **convexité** et la **Lipschitzianité** du gradient. Ces propriétés permettent de garantir la convergence des algorithmes utilisés.

Nous implémentons ensuite des **algorithmes de gradient projeté**, d’abord dans un cadre général, puis dans un espace restreint dont la convexité est assurée.

Enfin, nous introduisons **deux contraintes explicites** et utilisons une **méthode de pénalisation** pour obtenir un minimum admissible et identifier les contraintes actives. Le projet se termine par l’implémentation de la **méthode de Newton-Lagrange**.

---

##  Overview (EN)

This repository presents a study on **constrained function minimization**, approached through both theoretical analysis and algorithmic implementation.

We begin by examining key mathematical conditions such as **convexity** and **Lipschitz continuity of the gradient** that ensure the existence of a minimum and support the convergence of optimization methods.

The notebook then explores **projected gradient algorithms**, first applied in a general setting, and later within a carefully defined convex domain to enhance precision and feasibility.

In the final section, we introduce two **explicit constraints** and apply a **penalty-based approach** to identify a valid minimum and determine which constraints are active. The work concludes with the implementation of the Newton-Lagrange method, designed for problems involving equality constraints.

---

## AUTEURS / AUTHORS

**Aboukacem Elias**  
**Lahontaa Theo**
