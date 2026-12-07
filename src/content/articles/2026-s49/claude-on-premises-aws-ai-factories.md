---
title: "Claude disponible sur site, dans les centres de données des clients, via AWS AI Factories"
date: 2026-12-02
summary: "AWS et Anthropic ont annoncé le 2 décembre que les modèles Claude peuvent désormais tourner dans les centres de données des clients, via les AWS AI Factories et Amazon Bedrock. Une préversion de Claude Managed Agents pour Bedrock est aussi annoncée."
category: ia
importance: moyen
score:
  impact: 2
  urgence: 1
  perimetre: 2
  pertinence: 3
tags: ["Anthropic", "Claude", "AWS", "Bedrock", "on-premises", "souveraineté"]
actions:
  - type: rien
    detail: "Pas d'action technique : bon exemple à citer pour expliquer qu'une IA générative peut être hébergée sur site quand les données ne doivent pas sortir de l'entreprise."
sources:
  - title: "About Amazon — AWS and Anthropic bring Claude on-premises via AI Factories (2 décembre 2026)"
    url: "https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents"
---

## Ce qui s'est passé

Le **2 décembre 2026**, **AWS** et **Anthropic** ont annoncé une extension de leur partenariat. Pour la première fois, les modèles **Claude** (Opus, Sonnet, Haiku et Fable) sont disponibles **sur site** : l'inférence, c'est-à-dire l'exécution du modèle, se fait dans le **centre de données du client**, et non dans le cloud public.

Cela passe par les **AWS AI Factories**, une offre où AWS installe et gère une infrastructure d'IA chez le client, pilotée avec les mêmes outils qu'**Amazon Bedrock**. AWS met en avant sa technologie **Nitro** pour isoler les modèles et les données.

Les deux entreprises annoncent aussi **Claude Managed Agents pour Amazon Bedrock**, en préversion, pour faire tourner des agents gérés directement depuis Bedrock.

Ces informations viennent du site de presse d'Amazon ; je ne les ai pas retrouvées sur le site d'Anthropic au moment de la rédaction.

## Qui est concerné ?

Surtout les grandes organisations soumises à des contraintes fortes sur la localisation des données : banques, énergie, secteur public. Amazon cite notamment Akbank et Petrobras parmi les organisations intéressées. Ce n'est pas une offre pour une PME.

## Pourquoi c'est important pour moi

Un frein fréquent à l'usage de l'IA générative en entreprise est la **sortie des données** vers un cloud externe. Cette offre montre que les grands modèles commerciaux peuvent aussi être hébergés **dans le centre de données du client**, comme le sont déjà des modèles ouverts.

Pour l'administrateur, cela déplace le sujet : on ne parle plus seulement d'un abonnement à une API, mais d'une **infrastructure à héberger** (alimentation, refroidissement, réseau, supervision), même si elle est gérée par le fournisseur.
