---
title: "Mistral 5 Nano et Flash : des modèles à poids ouverts pensés pour l'hébergement sur site"
date: 2026-12-17
summary: "Mistral AI a publié le 17 décembre, en préversion, deux modèles à poids ouverts développés avec NVIDIA : Mistral 5 Nano (95 milliards de paramètres, 7 milliards actifs) et Mistral 5 Flash (422 milliards, 24 milliards actifs). Nano tient sur un seul GPU de classe Hopper ; la licence impose un accord séparé aux hébergeurs et aux grandes entreprises."
category: ia
importance: moyen
score:
  impact: 2
  urgence: 1
  perimetre: 2
  pertinence: 3
tags: ["Mistral AI", "NVIDIA", "poids ouverts", "IA sur site", "souveraineté"]
actions:
  - type: surveiller
    detail: "Si un projet d'assistant IA interne est envisagé : regarder Mistral 5 Nano comme candidat hébergeable sur site, en vérifiant d'abord les conditions de la licence pour l'organisation."
  - type: rien
    detail: "Préversion : pas de déploiement en production à ce stade."
sources:
  - title: "Mistral AI — Mistral 5. Nano and Flash (17 décembre 2026)"
    url: "https://mistral.ai/news/mistral-5/"
---

## Ce qui s'est passé

Le **17 décembre 2026**, la société française **Mistral AI** a présenté deux nouveaux modèles de langage, publiés en **préversion** et à **poids ouverts** (les fichiers du modèle sont téléchargeables) :

- **Mistral 5 Nano** : 95 milliards de paramètres au total, dont environ **7 milliards actifs** à chaque calcul ;
- **Mistral 5 Flash** : 422 milliards de paramètres, dont environ **24 milliards actifs**.

Ce sont des modèles à **mélange d'experts** (*mixture of experts*, MoE) : seule une partie du réseau travaille pour chaque mot généré, ce qui réduit le coût de calcul. Ils ont été développés **avec NVIDIA**, dont les équipes Nemotron ont participé au pré-entraînement.

Selon Mistral, **Nano fonctionne sur un seul GPU NVIDIA de génération Hopper**. Les poids sont publiés sur Hugging Face, et les modèles sont aussi accessibles par l'API de Mistral et OpenRouter. Tarifs annoncés en préversion, par million de jetons : 0,21 dollar en entrée et 0,60 dollar en sortie pour Flash, moitié moins pour Nano.

## Qui est concerné ?

La licence, appelée **Mistral Ecosystem Open-Weight 5**, est présentée comme un **MIT modifié** : usage libre, sauf pour les **hébergeurs qui revendent le modèle** et les **grandes entreprises**, qui doivent signer un accord avec Mistral. Je n'ai pas lu le texte complet de la licence : les seuils exacts sont à vérifier avant tout usage professionnel.

Les scores de performance publiés (par exemple 40,4 à l'indice d'Artificial Analysis pour Flash) sont **ceux de Mistral** et n'avaient pas été confirmés de façon indépendante dans les sources consultées.

## Pourquoi c'est important pour moi

Mistral met en avant l'exécution **entièrement sur sa propre infrastructure**, par exemple pour des usages de cyberdéfense ou dans un centre de données privé. Pour une organisation qui ne veut pas envoyer ses documents ou ses journaux à un service cloud américain, un modèle qui tient sur un serveur à un GPU devient une option concrète : assistant interne branché sur Nextcloud, aide à l'analyse de journaux, rédaction de scripts.

Il reste à évaluer le coût du matériel, la qualité réelle en français sur des tâches d'administration, et à attendre la version finale avant de construire quoi que ce soit dessus.
