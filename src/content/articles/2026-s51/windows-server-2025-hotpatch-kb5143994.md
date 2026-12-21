---
title: "Windows Server 2025 : un hotpatch hors bande corrige des échecs de démarrage (0xC0000428)"
date: 2026-12-14
summary: "Microsoft a publié le 14 décembre le hotpatch KB5143994 pour Windows Server 2025 (et KB5144098 pour Windows 11) : après les hotpatchs de décembre, certains appareils pouvaient refuser de démarrer avec l'erreur 0xC0000428. Le problème n'a été constaté qu'en interne chez Microsoft."
category: reseau-os
importance: info
score:
  impact: 1
  urgence: 1
  perimetre: 1
  pertinence: 4
tags: ["Windows Server 2025", "hotpatch", "Windows Update", "démarrage"]
actions:
  - type: rien
    detail: "Sur un Windows Server 2025 inscrit au hotpatch : le correctif s'installe seul via Windows Update, sans redémarrage. Rien à faire si ce n'est vérifier sa présence."
  - type: surveiller
    detail: "Si un serveur hotpatché affiche 0xC0000428 au démarrage, se référer à l'article KB5143994 avant toute autre manipulation."
sources:
  - title: "Microsoft Support — December 14, 2026—Hotpatch KB5143994 (OS Build 26100.33923) Out-of-band"
    url: "https://support.microsoft.com/help/5143994"
  - title: "Microsoft Learn — Windows message center (entrée du 14 décembre 2026)"
    url: "https://learn.microsoft.com/en-us/windows/release-health/windows-message-center"
---

## Ce qui s'est passé

Le **hotpatch** permet d'appliquer certaines mises à jour de sécurité de Windows Server 2025 **sans redémarrer** le serveur. Il est disponible pour les machines inscrites à ce programme.

Le **14 décembre 2026**, Microsoft a publié un hotpatch **hors bande** (en dehors du calendrier habituel), **KB5143994**, qui amène Windows Server 2025 au build **26100.33923**. Il corrige un défaut introduit par les hotpatchs publiés à partir du **8 décembre** (KB5134633, KB5143439, KB5143588) : au redémarrage suivant, Windows pouvait **ne pas réussir à vérifier la signature de certains pilotes** hotpatchés chargés au démarrage, et s'arrêter avec l'erreur **0xC0000428**.

Microsoft précise que le problème n'a été observé que sur **un petit nombre d'appareils de son propre parc**, sans signalement chez des clients. L'équivalent pour Windows 11 (24H2, 25H2 et 26H2) est **KB5144098**.

## Qui est concerné ?

- Windows Server 2025 et Windows 11 **inscrits au hotpatch** et ayant reçu les hotpatchs de décembre.
- Les serveurs qui reçoivent les mises à jour cumulatives classiques (avec redémarrage) ne sont pas concernés par ce correctif.

Le KB5143994 est distribué **uniquement par Windows Update**, s'installe automatiquement et **ne demande pas de redémarrage**. Il n'est pas proposé dans le catalogue Microsoft Update ni dans WSUS.

## Pourquoi c'est important pour moi

L'impact réel semble très limité, d'où le niveau « info ». Le sujet illustre toutefois une limite du hotpatch : la mise à jour s'applique sans redémarrage, mais un défaut peut ne se révéler qu'au **redémarrage suivant**, parfois plusieurs semaines plus tard. C'est un argument pour redémarrer régulièrement les serveurs hotpatchés pendant une fenêtre de maintenance maîtrisée, plutôt que de découvrir un problème lors d'une coupure imprévue.

Le mois dernier, un autre hotpatch d'urgence de Windows Server 2025 corrigeait déjà des écrans bleus liés à IPv6 (voir l'édition de la semaine 48).

Vérifier la présence du correctif :

```powershell
Get-HotFix -Id KB5143994 -ErrorAction SilentlyContinue
(Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion').UBR
```

Un UBR (numéro de révision) égal ou supérieur à 33923 indique que le build corrigé est en place.
