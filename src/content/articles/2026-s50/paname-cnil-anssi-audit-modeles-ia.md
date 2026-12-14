---
title: "PANAME : la CNIL et l'ANSSI publient un outil libre pour auditer les fuites de données des modèles d'IA"
date: 2026-12-08
summary: "La CNIL, Inria, le PEReN et l'ANSSI ont publié le 8 décembre la première version de PANAME, une bibliothèque en source ouverte qui évalue le risque qu'un modèle d'IA restitue des données personnelles mémorisées pendant son entraînement. L'outil standardise les étapes d'un audit de confidentialité."
category: ia
importance: info
score:
  impact: 2
  urgence: 1
  perimetre: 2
  pertinence: 2
tags: ["CNIL", "ANSSI", "IA", "RGPD", "données personnelles", "open source"]
actions:
  - type: rien
    detail: "Aucune action requise. Outil à connaître si un projet interne entraîne ou affine un modèle sur des données contenant des informations personnelles."
sources:
  - title: "CNIL — La CNIL, Inria, le PEReN et l'ANSSI publient PANAME (8 décembre 2026)"
    url: "https://www.cnil.fr/fr/paname"
---

## Ce qui s'est passé

Le **8 décembre 2026**, quatre organismes publics français — la **CNIL**, **Inria**, le **PEReN** (Pôle d'expertise de la régulation numérique) et l'**ANSSI** — ont publié la première version de **PANAME** (*Privacy AuditiNg of Ai ModEls*). L'annonce accompagnait la journée « Évaluation et sécurité de l'IA » de l'INESIA, le 7 décembre.

PANAME est une **bibliothèque logicielle en source ouverte**, disponible sur GitHub. Elle sert à mesurer le risque de **mémorisation** : un modèle d'IA peut retenir des morceaux de ses données d'entraînement et les **restituer** quand on l'interroge habilement, y compris des données personnelles.

L'outil découpe un audit en **cinq étapes** standard : se connecter au modèle, préparer les jeux de données, lancer une méthode d'extraction, calculer des indicateurs de risque, produire un rapport. Il fonctionne avec plusieurs types de modèles, dont ceux accessibles par une API compatible OpenAI ou au format GGUF (le format courant des modèles exécutés en local).

Le projet, lancé en 2025, a été testé par une trentaine d'utilisateurs industriels. La CNIL prévient qu'un audit **négatif n'exclut pas** tout risque de fuite. Un défi scientifique et un atelier sont annoncés pour début 2027.

## Qui est concerné ?

Les organisations qui **entraînent ou affinent** des modèles sur leurs propres données (tickets de support, courriels, dossiers clients…), ainsi que les auditeurs et délégués à la protection des données.

## Pourquoi c'est important pour moi

Le RGPD s'applique aussi aux modèles d'IA : si un modèle peut ressortir des données personnelles, c'est un traitement à maîtriser. Voir l'**ANSSI** associée au projet confirme que la fuite de données par un modèle est aussi traitée comme un **sujet de sécurité**, pas seulement de conformité.

Pour moi, c'est surtout un outil à connaître et un bon argument : avant de brancher un modèle affiné sur des données internes, on peut désormais le tester avec un outil public et reconnu.
