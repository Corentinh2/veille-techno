---
title: "Mitel MiCollab : le CERT-FR signale des compromissions, sans correctif disponible"
date: 2026-12-02
summary: "Le CERT-FR a publié le 2 décembre l'alerte CERTFR-2026-ALE-018 : de nouvelles failles de Mitel MiCollab et MiVoice Business Solution Virtual Instance sont activement exploitées, et les correctifs ne sont pas encore publiés. Le CERT-FR a connaissance de plusieurs compromissions, avec rebond vers des serveurs Windows."
category: cybersecurite
importance: critique
score:
  impact: 5
  urgence: 5
  perimetre: 2
  pertinence: 4
tags: ["Mitel", "MiCollab", "CERT-FR", "communications unifiées", "exploitation active"]
actions:
  - type: surveiller
    detail: "Si l'entreprise utilise MiCollab ou MiVoice Business Solution Virtual Instance : rechercher les indicateurs de compromission listés dans l'alerte du CERT-FR (sur l'appliance et sur les serveurs Windows joignables) et bloquer les adresses réseau indiquées."
  - type: patcher
    detail: "Appliquer sans attendre les mesures de contournement de Mitel (limiter l'accès au composant de conférence audio, web et vidéo), puis installer les correctifs dès leur publication."
sources:
  - title: "CERT-FR — CERTFR-2026-ALE-018 : Multiples vulnérabilités dans Mitel MiCollab et MiVoice Business Solution Virtual Instance (2 décembre 2026)"
    url: "https://cert.cyber.gouv.fr/alerte/CERTFR-2026-ALE-018/"
---

## Ce qui s'est passé

**MiCollab** est la suite de communications unifiées de Mitel (messagerie, conférence, mobilité), souvent exposée sur Internet pour les utilisateurs nomades.

Le **16 novembre 2026**, Mitel avait corrigé cinq failles dans le composant de conférence audio, web et vidéo de MiCollab, dont un téléversement de fichiers et une exécution de code à distance **sans authentification** (CVE-2026-133275, CVE-2026-133323, entre autres).

Le **2 décembre**, Mitel a publié un nouvel avis (MISA-2026-0015) : d'**autres failles, sans identifiant CVE**, sont **activement exploitées**. Le CERT-FR a publié le même jour l'alerte **CERTFR-2026-ALE-018**, mise à jour le 3 décembre. Il indique avoir connaissance de **plusieurs compromissions** et soupçonne fortement l'usage d'un **agent automatisé** par les attaquants.

## Qui est concerné ?

- **MiCollab 10.3.0.18** et versions antérieures.
- **MiVoice Business Solution Virtual Instance R2.1.0.9-2** et versions antérieures.

À la date de l'alerte, **aucun correctif n'est publié** pour ces nouvelles failles. Mitel propose des mesures de contournement et des scripts de durcissement, accessibles via son portail partenaires.

## Pourquoi c'est important pour moi

D'après les indicateurs publiés par le CERT-FR, les attaquants ne restent pas sur l'appliance : ils rebondissent vers des **serveurs Windows**, où le CERT-FR a retrouvé des outils d'élévation de privilèges et des **copies de la mémoire du processus LSASS** (qui contient des identifiants) et de la base de registre. C'est exactement l'environnement que j'administre.

Pourquoi « critique » malgré un périmètre limité : la faille est exploitée, sans correctif, et mène à des vols d'identifiants Windows. Même sans Mitel chez nous, la leçon vaut pour tout équipement de bordure.

## Vérification rapide

L'alerte du CERT-FR liste les fichiers et chemins à rechercher, côté appliance Linux comme côté Windows, avec leurs empreintes SHA-256. Sur Windows, un premier contrôle consiste à examiner le contenu inhabituel de `C:\Windows\Temp` sur les serveurs joignables depuis MiCollab.
