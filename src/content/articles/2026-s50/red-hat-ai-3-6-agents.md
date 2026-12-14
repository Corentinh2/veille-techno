---
title: "Red Hat AI 3.6 veut encadrer les agents IA autonomes en entreprise"
date: 2026-12-08
summary: "Red Hat a annoncé le 8 décembre Red Hat AI 3.6, centré sur le contrôle des agents IA autonomes : passerelle MCP en disponibilité générale, bacs à sable OpenShell en aperçu technique, et nouvelles fonctions d'inférence distribuée. La version doit être disponible plus tard en décembre."
category: ia
importance: moyen
score:
  impact: 2
  urgence: 1
  perimetre: 2
  pertinence: 3
tags: ["Red Hat", "OpenShift", "agents IA", "MCP", "Kubernetes", "inférence"]
actions:
  - type: rien
    detail: "Aucune action requise. À garder en tête comme exemple d'architecture pour encadrer des agents IA (passerelle d'accès aux outils, isolation, journalisation)."
sources:
  - title: "Red Hat — Red Hat brings autonomous AI agents under enterprise control with Red Hat AI 3.6 (8 décembre 2026)"
    url: "https://www.redhat.com/en/about/press-releases/red-hat-brings-autonomous-ai-agents-under-enterprise-control-red-hat-ai-36"
  - title: "Help Net Security — Red Hat AI 3.6 adds sandboxes and access controls for autonomous agents (9 décembre 2026)"
    url: "https://www.helpnetsecurity.com/2026/12/09/red-hat-ai-3-6/"
---

## Ce qui s'est passé

Le **8 décembre 2026**, Red Hat a annoncé **Red Hat AI 3.6**, sa plateforme pour faire tourner des modèles et des agents d'IA sur **OpenShift** (sa distribution Kubernetes) et d'autres plateformes Kubernetes prises en charge. Elle doit être **disponible plus tard en décembre**.

Le thème central est le **contrôle des agents autonomes**, ces programmes d'IA qui enchaînent seuls des actions (appeler des outils, lire des données, lancer des commandes). Principales nouveautés, avec leur statut :

- **MCP Gateway** — **disponible** (GA) : une passerelle unique pour contrôler l'accès des agents aux outils exposés via **MCP** (*Model Context Protocol*, le protocole standard qui relie un agent à des outils).
- **OpenShell** — **aperçu technique** : exécuter des agents existants dans des **environnements isolés** (bacs à sable).
- **Models-as-a-Service** : un portail en libre-service pour consommer des modèles, avec des garde-fous intégrés. Le communiqué est contradictoire sur le statut de l'enregistrement de modèles externes (« aperçu technique » dans le texte, « disponible » dans le résumé).
- **llm-d** (inférence distribuée) : traitement par lots et séparation des phases de calcul en disponibilité générale ; ordonnancement adapté à l'inférence étendu à Amazon EKS.

## Qui est concerné ?

Les organisations qui hébergent elles-mêmes des modèles d'IA sur Kubernetes, surtout dans les grands comptes. Pour un petit parc, c'est surtout un indicateur de tendance.

## Pourquoi c'est important pour moi

Ce qui m'intéresse ici, ce n'est pas le produit lui-même mais la **façon dont on sécurise des agents IA** : un point de passage obligé (la passerelle MCP) pour savoir quel agent appelle quel outil, de l'**isolation** pour limiter les dégâts en cas de dérive, et de la **journalisation**. Ce sont les mêmes principes que pour un compte de service classique : moindre privilège, cloisonnement, traçabilité.

Attention aux annonces : plusieurs fonctions mises en avant restent en **aperçu technique**, donc sans support en production.
