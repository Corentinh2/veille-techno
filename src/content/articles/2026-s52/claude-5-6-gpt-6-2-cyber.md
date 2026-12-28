---
title: "Claude Opus 5.6 et GPT-6.2 Cyber : de nouveaux modèles, avec des garde-fous côté cyber"
date: 2026-12-21
summary: "Le 21 décembre, Anthropic a publié Claude Opus 5.6 et Sonnet 5.6 au même tarif par jeton que les versions précédentes, et OpenAI a présenté GPT-6.2 Cyber, réservé à des clients sélectionnés. Les deux éditeurs mettent en avant des filtres sur les usages sensibles."
category: ia
importance: info
score:
  impact: 1
  urgence: 1
  perimetre: 3
  pertinence: 2
tags: ["IA", "Anthropic", "Claude", "OpenAI", "GPT", "cybersécurité"]
actions:
  - type: rien
    detail: "Aucune action requise. Si un script appelle un modèle par API, tester la nouvelle version à part avant de changer l'identifiant utilisé."
sources:
  - title: "Anthropic — Introducing Claude Opus 5.6 and Claude Sonnet 5.6 (21 décembre 2026)"
    url: "https://www.anthropic.com/news/claude-opus-5-6"
  - title: "OpenAI — Introducing GPT-6.2 Cyber and cyber-critical models in Daybreak (21 décembre 2026)"
    url: "https://openai.com/index/introducing-gpt-6-2-cyber/"
---

## Ce qui s'est passé

Deux annonces sont tombées le même jour, le **21 décembre 2026**.

**Anthropic** a publié **Claude Opus 5.6** et **Claude Sonnet 5.6**. Le prix par jeton (l'unité de texte facturée) reste celui des versions 5.5. L'éditeur explique avoir retardé la sortie générale d'Opus 5.6 pour renforcer ses protections. Des filtres repèrent certaines demandes à risque, par exemple en biologie ou en cryptographie, et les **redirigent vers un modèle moins capable** en prévenant l'utilisateur.

**OpenAI** a présenté **GPT-6.2 Cyber**, un modèle destiné à la recherche en sécurité. Il n'est pas public : il est réservé à des clients sélectionnés du programme **Daybreak Red**. OpenAI annonce **82,7 %** de réussite pour obtenir une exécution de code sur le test ExploitBench Plus. Les clients approuvés restent soumis à une surveillance des abus et à des blocages sur les activités les plus risquées.

Les performances citées sont celles des **éditeurs**. Je n'ai pas trouvé de mesure indépendante dans les sources consultées.

## Qui est concerné ?

- Les utilisateurs de Claude et les développeurs qui l'appellent par API.
- Les équipes de recherche en sécurité qui peuvent demander l'accès au programme d'OpenAI.

## Pourquoi c'est important pour moi

L'effet immédiat sur l'administration système est faible, d'où le niveau **info**. Deux points méritent quand même d'être retenus.

D'abord, un outil capable d'écrire des codes d'attaque fonctionnels dans la majorité des cas d'un test réduit encore le temps entre la publication d'une faille et son exploitation. Cela rejoint le constat du C4, présenté dans cette même édition.

Ensuite, un service d'IA peut **changer de modèle en cours de route** à cause d'un filtre. Pour un script d'administration ou d'analyse de journaux, il faut donc :

- noter précisément le modèle utilisé ;
- prévoir le cas d'un refus ou d'une réponse différente ;
- garder une validation humaine avant toute action sur un serveur ;
- ne pas envoyer de secrets ni de données personnelles dans les requêtes.
