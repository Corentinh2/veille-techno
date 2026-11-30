---
title: "Drupal : une deuxième faille critique du cœur exploitée en une semaine"
date: 2026-11-25
summary: "Une semaine après SA-CORE-2026-017, Drupal a publié le 25 novembre l'avis SA-CORE-2026-019 (CVE-2026-136716), un contournement de contrôle d'accès « hautement critique » déjà exploité. Il touche les sites restés dans certains états d'installation. La CISA l'a ajouté à son catalogue KEV le 27 novembre."
category: cybersecurite
importance: critique
score:
  impact: 5
  urgence: 5
  perimetre: 3
  pertinence: 3
cve: ["CVE-2026-136716"]
tags: ["Drupal", "CMS", "PHP", "CISA KEV", "web"]
actions:
  - type: patcher
    detail: "Mettre à jour tout site Drupal en 11.4.14, 11.3.23 ou 10.6.23, puis lancer update.php."
  - type: patcher
    detail: "Bloquer l'accès à /core/install.php au niveau du serveur web (Apache ou NGINX) sur les sites déjà installés."
  - type: surveiller
    detail: "Rechercher dans les journaux d'accès des requêtes vers install.php depuis le 18 novembre et vérifier la liste des comptes administrateurs."
sources:
  - title: "Drupal — SA-CORE-2026-019 : Drupal core, Highly critical, Access bypass"
    url: "https://www.drupal.org/sa-core-2026-019"
  - title: "CISA — CISA Adds Three Known Exploited Vulnerabilities to Catalog (27 novembre 2026)"
    url: "https://www.cisa.gov/news-events/alerts/2026/11/27/cisa-adds-three-known-exploited-vulnerabilities-catalog"
  - title: "BleepingComputer — Drupal warns of new site takeover flaw exploited in attacks"
    url: "https://www.bleepingcomputer.com/news/security/drupal-warns-of-new-access-bypass-flaw-exploited-in-attacks/"
---

## Ce qui s'est passé

Ce sujet prolonge l'article de cette même édition sur la faille **SA-CORE-2026-017** (CVE-2026-132165), corrigée le 18 novembre et exploitée dès le lendemain.

Le **25 novembre 2026**, l'équipe de sécurité de Drupal a publié un nouvel avis, **SA-CORE-2026-019**, pour la **CVE-2026-136716**. Il s'agit d'un **contournement de contrôle d'accès** noté « hautement critique » (21/25 sur l'échelle de risque propre à Drupal). L'avis indique explicitement que la faille est **déjà exploitée** et que du code d'attaque circule.

D'après Drupal, le correctif précédent ne protégeait pas complètement les sites laissés dans **certains états d'installation**. Le script d'installation reste donc la porte d'entrée.

Le **27 novembre**, la CISA (agence américaine de cybersécurité) a ajouté la CVE-2026-136716 à son catalogue **KEV** des failles activement exploitées, en même temps que deux failles de GeoServer.

## Qui est concerné ?

Versions vulnérables : toutes les versions **antérieures à 10.6.23**, les **11.0 à 11.3.22** et les **11.4.0 à 11.4.13**. Versions corrigées : **11.4.14**, **11.3.23** et **10.6.23**.

Les branches 11.2 et 10.5 (et plus anciennes) ne sont plus maintenues : il faut passer sur une branche supportée.

Drupal ne publie pas de score CVSS pour cet avis. Aucun score officiel n'a donc été repris ici.

## Pourquoi c'est important pour moi

Deux failles critiques exploitées en une semaine sur le même composant montrent que les attaquants surveillent les correctifs Drupal de près. Un site Drupal hébergé sur un serveur Linux que j'administre peut servir de point d'entrée vers le reste du réseau.

Le bon réflexe va au-delà de la mise à jour : **interdire l'accès au script d'installation** une fois le site en production. Cette mesure protège aussi contre les futures failles du même type.

## Vérification rapide

```bash
# Version de Drupal (avec Drush)
drush status --field=drupal-version
# Tentatives d'accès au script d'installation
grep -h "core/install.php" /var/log/nginx/access.log* /var/log/apache2/access.log* 2>/dev/null | tail -n 20
```
