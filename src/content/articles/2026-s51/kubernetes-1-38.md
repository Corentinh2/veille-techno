---
title: "Kubernetes 1.38 publié, la branche 1.35 sort du support actif le 28 décembre"
date: 2026-12-16
summary: "Kubernetes 1.38 « The Lotus of the Heart » est sorti le 16 décembre avec 69 évolutions, dont 12 passées en stable. Dans la foulée, la version 1.35 quitte le support actif le 28 décembre et ne recevra plus que des correctifs de maintenance jusqu'à fin février 2027."
category: infra-cloud-devops
importance: moyen
score:
  impact: 2
  urgence: 2
  perimetre: 3
  pertinence: 3
tags: ["Kubernetes", "conteneurs", "cycle de vie", "DevOps"]
actions:
  - type: surveiller
    detail: "Inventorier les clusters encore en 1.35 ou plus ancien et planifier la montée de version avant la fin de maintenance de la 1.35 (28 février 2027)."
  - type: tester
    detail: "Avant toute mise à niveau vers 1.38, lire la section des suppressions et dépréciations des notes de version et tester sur un cluster de recette."
sources:
  - title: "Kubernetes — Kubernetes v1.38: The Lotus of the Heart (16 décembre 2026)"
    url: "https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/"
  - title: "endoflife.date — Kubernetes"
    url: "https://endoflife.date/kubernetes"
---

## Ce qui s'est passé

Le **16 décembre 2026**, le projet Kubernetes a publié la version **1.38**, baptisée « **The Lotus of the Heart** ». Elle compte **69 évolutions** (*enhancements*) :

- **12** passent en **stable** (fonctionnalités considérées comme définitives) ;
- **28** passent en **bêta** (activées par défaut pour la plupart, encore susceptibles d'évoluer) ;
- **29** arrivent en **alpha** (désactivées par défaut, pour essai).

Parmi les fonctionnalités annoncées comme stables figurent les ressources définies au niveau du pod et leur redimensionnement à chaud, ainsi que le passage de `kubectl` aux WebSockets pour les commandes interactives. L'**ordonnancement tenant compte des charges de travail** (*workload-aware scheduling*) passe en bêta, et le blog du projet lui a consacré un article dédié le 17 décembre.

La version supprime aussi d'anciennes API et des variables d'environnement de `kubectl` qui permettaient de désactiver les WebSockets. Je n'ai pas pu relire cette partie mot à mot : la liste exacte est à vérifier dans les notes de version avant une mise à niveau.

## Qui est concerné ?

Toute personne qui gère un cluster Kubernetes, qu'il soit autogéré (kubeadm, k3s, RKE2) ou managé dans le cloud.

Le cycle de vie compte autant que les nouveautés. D'après endoflife.date :

| Version | Fin du support actif | Fin de maintenance |
|---|---|---|
| 1.35 | 28 décembre 2026 | 28 février 2027 |
| 1.38 | 28 décembre 2027 | 28 février 2028 |

## Pourquoi c'est important pour moi

Kubernetes publie trois versions mineures par an et chacune n'est maintenue qu'environ quatorze mois : un cluster qui n'est pas mis à jour régulièrement se retrouve vite sans correctifs de sécurité. Dans une infrastructure décrite en code (Terraform, Ansible), la version de Kubernetes est souvent fixée dans une variable ; c'est elle qu'il faut faire évoluer, branche par branche, sans sauter de version mineure.

Vérifier les versions du cluster :

```bash
kubectl version
kubectl get nodes -o wide
```

Pas d'urgence de sécurité ici : c'est une mise à jour à planifier.
