---
title: "Windows Server 2025 : un hotpatch d'urgence corrige des écrans bleus liés à IPv6"
date: 2026-11-25
summary: "Microsoft a publié le 25 novembre la mise à jour hors cycle KB5138318 pour les serveurs Windows Server 2025 en mode hotpatch. Le hotpatch de novembre (KB5131077) pouvait provoquer un arrêt 0x139 sur les serveurs recevant des annonces de routeur IPv6 avec des routes à durée limitée."
category: reseau-os
importance: moyen
score:
  impact: 3
  urgence: 2
  perimetre: 2
  pertinence: 4
tags: ["Windows Server 2025", "hotpatch", "IPv6", "mise à jour hors cycle"]
actions:
  - type: surveiller
    detail: "Vérifier que KB5138318 est bien installé sur les Windows Server 2025 inscrits au hotpatch (installation automatique, sans redémarrage)."
  - type: tester
    detail: "Si des serveurs ont redémarré de façon inattendue en novembre, chercher l'arrêt 0x139 (KERNEL_SECURITY_CHECK_FAILURE) dans le journal Système."
sources:
  - title: "Microsoft — Windows message center : Out-of-band hotpatch update addresses stop error 0x139 on Windows Server 2025"
    url: "https://learn.microsoft.com/en-us/windows/release-health/windows-message-center"
  - title: "BleepingComputer — Microsoft pushes emergency hotpatch to fix Windows Server crashes"
    url: "https://www.bleepingcomputer.com/news/microsoft/new-out-of-band-oob-emergency-hotpatch-fixes-windows-server-2025-crashes/"
---

## Ce qui s'est passé

Le **25 novembre 2026**, Microsoft a publié une mise à jour **hors cycle** (en dehors du Patch Tuesday), **KB5138318**, réservée aux serveurs **Windows Server 2025** inscrits au **hotpatch**. Le hotpatch est le mode de mise à jour qui applique les correctifs en mémoire, sans redémarrage.

Elle corrige un problème apparu avec le hotpatch de sécurité de novembre (**KB5131077**). Certains serveurs s'arrêtaient avec l'erreur **0x139** (KERNEL_SECURITY_CHECK_FAILURE), autrement dit un écran bleu. Le plantage survenait à l'**expiration d'un minuteur de route**.

Ce n'est pas une mise à jour de sécurité. Elle s'installe **automatiquement** par Windows Update et prend effet **sans redémarrage**.

## Qui est concerné ?

Selon Microsoft, un **nombre limité** de serveurs : ceux en Windows Server 2025 inscrits au hotpatch, avec les **annonces de routeur** (Router Advertisement, RA) activées, et qui reçoivent des **routes IPv6 à durée de vie limitée**.

Les serveurs mis à jour selon le cycle classique (mise à jour cumulative avec redémarrage) ne sont pas cités par Microsoft.

## Pourquoi c'est important pour moi

Le hotpatch séduit parce qu'il évite les redémarrages mensuels. Cet incident rappelle qu'il n'élimine pas le risque de régression : il faut garder un **groupe pilote** avant le déploiement général, même pour ce type de mise à jour.

Il montre aussi qu'**IPv6** est souvent actif sans qu'on le sache sur des réseaux qu'on croit en IPv4 seul. Les annonces de routeur reçues par les serveurs méritent d'être connues et maîtrisées.

## Vérification rapide

```powershell
Get-HotFix -Id KB5138318, KB5131077 -ErrorAction SilentlyContinue
# Arrêts inattendus récents
Get-WinEvent -FilterHashtable @{LogName='System'; Id=1001,41} -MaxEvents 10 | Format-Table TimeCreated, Id, Message -Wrap
# Routes IPv6 apprises par annonce de routeur
Get-NetRoute -AddressFamily IPv6 | Where-Object Protocol -eq 'RouterAdvertisement'
```
