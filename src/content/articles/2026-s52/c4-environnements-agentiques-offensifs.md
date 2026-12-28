---
title: "Attaques menées par des agents IA : l'État français appelle à des mesures immédiates"
date: 2026-12-21
summary: "Le Centre de coordination des crises cyber (C4), qui réunit l'ANSSI et les services de l'État, confirme plusieurs incidents en France liés à des outils d'attaque pilotés par IA. Les failles sont parfois exploitées quelques heures après la sortie du correctif. La note liste six mesures à appliquer sans attendre."
category: ia
importance: eleve
score:
  impact: 4
  urgence: 3
  perimetre: 4
  pertinence: 4
tags: ["IA", "agents", "ANSSI", "C4", "surface d'attaque", "MFA"]
actions:
  - type: tester
    detail: "Écrire et tester une procédure pour couper rapidement un système d'Internet : qui décide, sur quel équipement, et comment continuer à travailler ensuite."
  - type: surveiller
    detail: "Lister ce qui est exposé sur Internet (administration, accès distants, bases de données) et créer une alerte sur les essais de mots de passe en rafale."
sources:
  - title: "CERT-FR — Menace associée aux environnements agentiques offensifs, CERTFR-2026-CTI-011 (21 décembre 2026)"
    url: "https://cert.cyber.gouv.fr/cti/CERTFR-2026-CTI-011/"
  - title: "CERT-FR — Note complète au format PDF"
    url: "https://cert.cyber.gouv.fr/uploads/CERTFR-2026-CTI-011.pdf"
---

## Ce qui s'est passé

Le **21 décembre 2026**, le **C4** (Centre de coordination des crises cyber : ANSSI, COMCYBER, DGA, DGSE et DGSI) a publié une note sur les **environnements agentiques offensifs**. Ce sont des plateformes de test d'intrusion où des agents IA enchaînent seuls la cartographie, l'exploitation, la propagation et le maintien dans le système. La note cite **Artex, Cairn, PentAGI et Cyberstrike**.

Le sujet avait été abordé en **semaine 48**, à partir de travaux de chercheurs. Le fait nouveau : l'État confirme **plusieurs incidents en France**, dans différents secteurs.

La note donne un exemple parlant. Le correctif de la faille **NemesIIS** (CVE-2026-142748) est sorti le **8 décembre à 19 h** ; des tentatives d'exploitation ont été vues dès **8 h 30 le lendemain**.

## Les mesures demandées

- pouvoir **isoler d'Internet** sans délai n'importe quel système ;
- traiter plus vite les **vulnérabilités critiques** ;
- retirer ou protéger (VPN, filtrage) toute **exposition non indispensable** ;
- limiter les accès des utilisateurs, en volume, en horaires et par zone géographique ;
- déployer l'**authentification multifacteur** ;
- **superviser** le réseau et les journaux, avec si possible une réaction automatique.

Le C4 demande aussi de préparer des **coupures volontaires**, à prévoir dans le plan de continuité d'activité (PCA).

## Comment reconnaître ce type d'attaque ?

Trois signaux sont décrits : des essais de mots de passe sur de nombreux comptes, des **rafales séparées par des pauses** pendant que le modèle décide de la suite, et surtout un enchaînement d'actions **extrêmement rapide**. Aucun ne suffit seul à conclure.

## Pourquoi c'est important pour moi

Appliquer les correctifs « dans la semaine » ne suffit plus pour un service exposé. Quand treize heures séparent le correctif des premières tentatives, la meilleure protection est de **ne pas être joignable** depuis Internet. Les mesures sont classiques : c'est leur délai d'application qui change.

Voir ce qu'un serveur Linux met à l'écoute, et compter les échecs SSH récents (le service s'appelle `sshd` sur RHEL) :

```bash
sudo ss -tulpn
sudo journalctl -u ssh --since "24 hours ago" | grep -c "Failed password"
```
