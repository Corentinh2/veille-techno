---
title: "Patch Tuesday de décembre : une faille critique dans Kerberos vise les contrôleurs de domaine"
date: 2026-12-08
summary: "Le Patch Tuesday du 8 décembre corrige plus de 1 300 vulnérabilités. La plus préoccupante pour un réseau Windows est la CVE-2026-132566 : une exécution de code à distance, sans authentification, dans le service Kerberos. Elle n'est pas signalée comme exploitée, mais touche le cœur d'Active Directory. Deux failles publiquement divulguées (Narrator et Entra Connect) sont aussi corrigées."
category: reseau-os
importance: critique
score:
  impact: 5
  urgence: 3
  perimetre: 5
  pertinence: 5
cve: ["CVE-2026-132566", "CVE-2026-135312", "CVE-2026-20961"]
cvss: 9.8
tags: ["Microsoft", "Patch Tuesday", "Kerberos", "Active Directory", "Windows Server", "Entra Connect"]
actions:
  - type: patcher
    detail: "Installer la mise à jour cumulative de décembre sur les contrôleurs de domaine en priorité, par vagues, en gardant au moins un contrôleur sain par site, puis sur les autres serveurs et postes."
  - type: patcher
    detail: "Mettre à jour Entra Connect Sync s'il est utilisé, et surveiller les éventuelles erreurs de synchronisation « InvalidHardMatch » après la mise à jour."
  - type: tester
    detail: "Valider l'authentification (ouverture de session, accès aux partages, services qui utilisent Kerberos) sur un contrôleur de test avant le déploiement général."
sources:
  - title: "Qualys — Microsoft Patch Tuesday, December 2026 Security Update Review"
    url: "https://blog.qualys.com/vulnerabilities-threat-research/2026/12/08/microsoft-patch-tuesday-december-2026-security-update-review"
  - title: "CrowdStrike — December 2026 Patch Tuesday: Updates and Analysis (8 décembre 2026)"
    url: "https://www.crowdstrike.com/en-us/blog/patch-tuesday-analysis-december-2026/"
---

## Ce qui s'est passé

Le **8 décembre 2026**, Microsoft a publié son dernier Patch Tuesday de l'année. Les décomptes varient selon les éditeurs de sécurité : **1 314** vulnérabilités dont 105 critiques pour CrowdStrike, **1 329** dont 108 critiques pour Qualys. L'écart vient de la façon de compter ; l'ordre de grandeur est le même.

Les deux failles **exploitées** listées ce mois sont traitées à part : Exchange OWA dans un article de cette semaine, Azure API Management dans l'édition de la semaine 49. Ici, je retiens ce qui touche directement un réseau Windows :

- **CVE-2026-132566 — Kerberos** : une écriture hors limites de mémoire qui permet à un attaquant **non authentifié** d'exécuter du code à distance. **Kerberos** est le protocole d'authentification d'Active Directory ; son service (le KDC) tourne sur les **contrôleurs de domaine**, port 88. CrowdStrike indique un score CVSS de **9,8**, sans interaction de l'utilisateur. La faille n'est pas signalée comme exploitée.
- **CVE-2026-135312 — Narrator** (publiquement divulguée) : avec un **accès physique**, le Narrateur permet de contourner l'écran de verrouillage et d'exécuter du code dans la session (CVSS 6,8 selon CrowdStrike).
- **CVE-2026-20961 — Entra Connect Sync** (publiquement divulguée) : un attaquant qui peut modifier un compte local synchronisé peut devenir **administrateur du tenant Entra** dans le cloud (CVSS 7,2 selon CrowdStrike). Le correctif bloque certaines associations de comptes, ce qui peut produire des erreurs « InvalidHardMatch ».

## Qui est concerné ?

- **Kerberos** : les serveurs Windows qui jouent le rôle de contrôleur de domaine sont la cible logique. Les sources consultées ne donnent pas la liste exacte des versions touchées : il faut se reporter au guide des mises à jour de Microsoft.
- **Narrator** : tous les postes Windows.
- **Entra Connect** : les organisations en identité hybride (AD local synchronisé avec Entra ID).

## Pourquoi c'est important pour moi

Une exécution de code sur un contrôleur de domaine, c'est la **prise de contrôle de tout le domaine**. Même sans exploitation connue, une faille de ce niveau dans Kerberos attire vite les attaquants une fois le correctif analysé.

Mettre à jour des contrôleurs de domaine demande de l'organisation : un à la fois, vérifier la réplication entre chaque redémarrage, ne jamais redémarrer tous les DC d'un site en même temps.

## Vérifier

```powershell
# Lister les contrôleurs de domaine et leur dernière mise à jour installée
Get-ADDomainController -Filter * | ForEach-Object {
  Get-HotFix -ComputerName $_.HostName | Sort-Object InstalledOn | Select-Object -Last 1 PSComputerName, HotFixID, InstalledOn
}
# État de la réplication après chaque redémarrage
repadmin /replsummary
```
