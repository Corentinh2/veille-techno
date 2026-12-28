---
title: "PaperCut NG/MF : serveurs attaqués, correctif annoncé pour le 29 décembre"
date: 2026-12-24
summary: "PaperCut signale des attaques ciblées contre les serveurs d'impression NG et MF accessibles depuis Internet, et prépare un correctif pour le 29 décembre 2026. Même les serveurs mis à jour le 10 décembre sont concernés. En attendant, le CERT-FR demande de couper tout accès depuis Internet."
category: cybersecurite
importance: critique
score:
  impact: 5
  urgence: 5
  perimetre: 3
  pertinence: 3
tags: ["PaperCut", "impression", "0-day", "CERT-FR"]
actions:
  - type: patcher
    detail: "Bloquer immédiatement tout accès Internet au serveur PaperCut, y compris via un proxy inverse, puis installer la version 26.0.8 ou 25.0.15 dès sa sortie le 29 décembre."
  - type: surveiller
    detail: "Chercher des traces de compromission : comptes administrateurs inconnus, fichiers inattendus dans server/lib-ext, server.log absent ou tronqué, connexions sortantes inhabituelles."
sources:
  - title: "CERT-FR — Alerte CERTFR-2026-ALE-025 (24 décembre 2026)"
    url: "https://cert.cyber.gouv.fr/alerte/CERTFR-2026-ALE-025/"
  - title: "PaperCut — Advance notice: security update scheduled for 29 December 2026"
    url: "https://www.papercut.com/kb/Main/advance-notice-papercut-ng-mf-security-update-scheduled-for-tuesday-29-december-2026/"
---

## Ce qui s'est passé

**PaperCut NG et MF** gèrent les impressions en entreprise et dans l'enseignement : quotas, droits, suivi des copieurs. Le **24 décembre 2026**, l'éditeur a annoncé à l'avance un correctif de sécurité important, et le CERT-FR a ouvert l'alerte **CERTFR-2026-ALE-025** le même jour.

PaperCut dit avoir connaissance d'une **exploitation ciblée** de serveurs joignables depuis Internet. Il évoque des attaques complexes, en plusieurs étapes, générées avec l'aide de l'IA.

Le correctif est prévu le **29 décembre**, à minuit heure de Paris (10 h à Sydney). Les numéros de CVE et les détails techniques seront publiés à ce moment-là. **La nature exacte des failles et leur score CVSS ne sont donc pas connus.**

## Qui est concerné ?

- PaperCut NG et MF **26.0.x avant 26.0.8** ;
- PaperCut NG et MF **25.0.x avant 25.0.15** ;
- les versions **24 et antérieures**, qui ne recevront pas de correctif.

Les versions 26.0.7 et 25.0.14, issues de la mise à jour du **10 décembre**, restent vulnérables. PaperCut Hive, Pocket, Mobility Print et Print Deploy ne sont pas touchés.

## Que faire en attendant ?

Le CERT-FR recommande de **bloquer toutes les connexions entrantes depuis Internet**, même lorsqu'elles passent par un proxy inverse, et d'utiliser un **VPN** pour les accès nécessaires. Changer de port ou masquer l'adresse ne protège pas.

Il faut aussi vérifier si le serveur a déjà été compromis : l'alerte donne une liste d'indices (comptes créés puis supprimés, redémarrages inexpliqués, extensions inconnues).

## Pourquoi c'est important pour moi

Un serveur d'impression est souvent oublié dans les plans de mise à jour, alors qu'il est relié à l'annuaire et tourne sur un serveur Windows ou Linux interne. La période des fêtes laisse en plus moins de monde pour réagir.

Je le classe en **critique** malgré l'absence de CVSS, parce que les attaques sont confirmées par l'éditeur et qu'aucun correctif n'est disponible à la fin de la période couverte.

Contrôle rapide sous Windows, à adapter si les ports par défaut (9191 et 9192) ont été changés :

```powershell
Get-NetTCPConnection -LocalPort 9191,9192 -State Listen,Established -ErrorAction SilentlyContinue |
  Select-Object LocalAddress, LocalPort, RemoteAddress, State
```
