---
title: "Cacti : une chaîne d'attaque publiée avant la sortie du correctif"
date: 2026-11-27
summary: "Un chercheur a publié le 27 novembre une preuve de concept, baptisée 4HTTP2SHELL, qui permet l'exécution de code sur l'outil de supervision Cacti 1.2.31. Les mainteneurs ont publié un correctif dans le code le 28 novembre, mais la version 1.2.32 n'est pas encore sortie. Aucune exploitation n'est signalée."
category: cybersecurite
importance: eleve
score:
  impact: 4
  urgence: 3
  perimetre: 2
  pertinence: 4
cvss: 8.8
tags: ["Cacti", "supervision", "PHP", "injection SQL", "Linux"]
actions:
  - type: patcher
    detail: "Désactiver tout de suite le compte invité de Cacti (Guest User réglé sur « No User »), ce qui bloque la chaîne d'attaque selon l'avis des mainteneurs."
  - type: patcher
    detail: "Installer Cacti 1.2.32 dès sa sortie, ou appliquer le correctif publié sur la branche 1.2.31."
  - type: surveiller
    detail: "Vérifier que l'interface de Cacti n'est pas accessible depuis Internet et contrôler la liste des comptes administrateurs."
sources:
  - title: "BleepingComputer — Unpatched Cacti zero-day with public PoC gives remote code execution"
    url: "https://www.bleepingcomputer.com/news/security/unpatched-cacti-zero-day-with-public-poc-gives-remote-code-execution/"
  - title: "Cacti (GitHub) — GHSA-5x85-g4vc-gq53 : Authenticated SQL injection via graph preview LIMIT clause"
    url: "https://github.com/Cacti/cacti/security/advisories/GHSA-5x85-g4vc-gq53"
---

## Ce qui s'est passé

**Cacti** est un outil libre de supervision réseau : il interroge les équipements en SNMP et trace des graphes de trafic et de charge.

Le **27 novembre 2026**, un chercheur a publié une preuve de concept baptisée **4HTTP2SHELL**. Elle permet d'exécuter du code sur un serveur Cacti 1.2.31, la dernière version publiée. Le correctif n'existait pas encore : on parle de faille « zero-day ».

Le **28 novembre**, les mainteneurs ont intégré un correctif aux branches de développement. Le **29 novembre**, ils ont publié l'avis **GHSA-5x85-g4vc-gq53**, qui décrit une **injection SQL** dans l'aperçu des graphes. Elle permet à un simple utilisateur de **devenir administrateur**. Score CVSS 3.1 : **8,8**. L'avis n'a pas encore de numéro CVE.

## Un point à bien comprendre

Les deux sources ne décrivent pas tout à fait la même chose :

- l'avis des mainteneurs parle d'un utilisateur **connecté** avec les droits par défaut d'un compte « Normal User » ;
- BleepingComputer explique que l'attaque **ne demande pas d'identifiants** si le **compte invité** de Cacti est activé.

Les deux versions sont compatibles : le compte invité fournit justement la session de départ. Les mainteneurs confirment que désactiver ce compte **casse la chaîne d'attaque**.

## Qui est concerné ?

Cacti **1.2.31 et versions antérieures**. La version **1.2.32** contiendra le correctif, mais elle n'était **pas encore publiée** au 30 novembre. On ne sait pas encore précisément quelles versions antérieures sont exploitables par la chaîne complète.

Au 27 novembre, BleepingComputer ne signalait **aucune exploitation**.

## Pourquoi c'est important pour moi

Cacti est encore très présent dans les équipes réseau. Il détient des identifiants SNMP vers les commutateurs et les routeurs. Un serveur de supervision compromis donne une vue complète du réseau et un point d'appui pour aller plus loin.

Avec une preuve de concept publique et sans version corrigée, la mesure de contournement (désactiver le compte invité) est la priorité.
