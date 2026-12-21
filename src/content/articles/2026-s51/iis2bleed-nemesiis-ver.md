---
title: "Serveurs IIS : IIS2Bleed entre au catalogue KEV et un ver exploite NemesIIS"
date: 2026-12-16
summary: "Deux failles de décembre visant les serveurs web Windows passent à l'exploitation active : IIS2Bleed (CVE-2026-145705, fuite mémoire dans HTTP.sys) a été ajoutée au catalogue KEV de la CISA le 16 décembre, et Microsoft signale depuis le 15 décembre un ver qui se propage via NemesIIS (CVE-2026-142748). Les correctifs du 8 et du 10 décembre, suivis d'un redémarrage, sont indispensables."
category: cybersecurite
importance: critique
score:
  impact: 5
  urgence: 5
  perimetre: 4
  pertinence: 5
cve: ["CVE-2026-145705", "CVE-2026-142748", "CVE-2026-105519"]
cvss: 7.5
tags: ["Microsoft", "IIS", "HTTP.sys", "ASP.NET", "Windows Server", "KEV", "ver"]
actions:
  - type: patcher
    detail: "Sur chaque serveur IIS : installer les mises à jour Windows et .NET Framework du 8 décembre 2026 et la mise à jour hors bande IIS du 10 décembre, puis redémarrer Windows (relancer IIS ne suffit pas)."
  - type: tester
    detail: "Si un serveur ne peut pas être corrigé tout de suite : désactiver HTTP/2 et HTTP/3 dans HTTP.sys (attention, cela casse gRPC) et restreindre l'accès par adresse IP."
  - type: surveiller
    detail: "Renouveler les machineKey ASP.NET des sites exposés et rechercher les tâches planifiées WinDefUpd et WinDefUpdBoot signalées par Microsoft."
sources:
  - title: "CISA — CISA Adds 22 Known Exploited Vulnerabilities to Catalog (16 décembre 2026)"
    url: "https://www.cisa.gov/news-events/alerts/2026/12/16/cisa-adds-22-known-exploited-vulnerabilities-catalog"
  - title: "Microsoft Security Blog — Critical ASP.NET and IIS vulnerabilities: Exploitation, mitigation, and Microsoft guidance (mis à jour le 15 décembre 2026)"
    url: "https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/"
  - title: "CERT-FR — CERTFR-2026-ALE-020 : Multiples vulnérabilités dans Microsoft .NET et Windows IIS (mise à jour du 17 décembre 2026)"
    url: "https://cert.cyber.gouv.fr/alerte/CERTFR-2026-ALE-020"
  - title: "Security Affairs — iis2bleed: how an HTTP/2 crash in Windows became remote code execution on IIS (9 décembre 2026)"
    url: "https://securityaffairs.com/205069/hacking/iis2bleed-how-an-http-2-crash-in-windows-became-remote-code-execution-on-iis.html"
---

## Ce qui s'est passé

Le Patch Tuesday du 8 décembre et la mise à jour d'urgence du 10 décembre ont corrigé plusieurs failles touchant **IIS**, le serveur web de Windows. Cette semaine, deux d'entre elles sont passées à l'exploitation à grande échelle.

**IIS2Bleed (CVE-2026-145705).** C'est une **lecture hors limites** dans **HTTP.sys**, le pilote noyau qui reçoit les requêtes HTTP avant IIS. Une requête HTTP/2 ou HTTP/3 demandant deux plages d'octets fait lire au serveur de la mémoire au-delà du fichier. Les chercheurs d'Equixly ont montré qu'on pouvait ainsi récupérer le contenu de `web.config`, dont la **machineKey** ASP.NET, puis exécuter du code sur le serveur. Microsoft la note 7,5 (fuite d'information) et la disait non exploitée le 9 décembre ; la **CISA** l'a ajoutée au catalogue **KEV** le **16 décembre**.

**NemesIIS (CVE-2026-142748).** Cette faille d'exécution de code à distance dans ASP.NET (.NET Framework 3.5 et 4.x) était déjà exploitée. Le **15 décembre**, Microsoft a ajouté à son blog la description d'un **ver** qui se propage seul : il crée des tâches planifiées `WinDefUpd` et `WinDefUpdBoot` exécutées en SYSTEM et scanne des plages d'adresses pour trouver d'autres serveurs. Le CERT-FR a mis à jour son alerte en ce sens le **17 décembre**.

## Qui est concerné ?

- IIS2Bleed : Windows 10, Windows 11, Windows Server 2019, 2022 et 2025, d'après la liste Microsoft citée par Security Affairs. L'exécution de code suppose HTTP/2 ou HTTP/3 actif et une machineKey écrite en clair dans `web.config`.
- NemesIIS : tout serveur IIS qui exécute des applications ASP.NET sur .NET Framework, Windows Server 2016 à 2025 compris.

## Pourquoi c'est important pour moi

Un ver supprime le délai dont on dispose habituellement : tout IIS exposé et non corrigé finira par être trouvé. Deux pièges :

1. le correctif ne s'applique qu'**après redémarrage de Windows** ;
2. corriger n'invalide pas une machineKey **déjà volée** : il faut la renouveler.

Vérification rapide en PowerShell :

```powershell
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 5
Get-ScheduledTask -TaskName 'WinDefUpd*' -ErrorAction SilentlyContinue
```

Une tâche `WinDefUpd` présente sur un serveur doit être traitée comme une compromission.
