---
title: "ZeroTier : intrusion chez l'éditeur du VPN, les réseaux hébergés sont à recréer"
date: 2026-12-25
summary: "ZeroTier a détecté le 21 décembre un accès non autorisé à ses systèmes. L'éditeur ne peut pas exclure que les clés des contrôleurs qu'il héberge aient été lues, ce qui permettrait d'ajouter des appareils à un réseau. Il conseille de recréer les réseaux, d'y migrer les appareils et de réinitialiser la double authentification."
category: cybersecurite
importance: eleve
score:
  impact: 4
  urgence: 4
  perimetre: 2
  pertinence: 3
tags: ["ZeroTier", "VPN", "incident", "fuite de données"]
actions:
  - type: patcher
    detail: "Si ZeroTier est utilisé avec le contrôleur hébergé : créer un nouveau réseau, y migrer les appareils, supprimer l'ancien, puis réinitialiser la double authentification et le mot de passe du compte."
  - type: surveiller
    detail: "Contrôler la liste des membres, des administrateurs et des routes de chaque réseau pour repérer un ajout inconnu depuis le 18 décembre."
sources:
  - title: "IT-Connect — ZeroTier : piratage et clés des contrôleurs (26 décembre 2026)"
    url: "https://www.it-connect.fr/zerotier-piratage-cles-controleur/"
  - title: "Forum Node-RED — Copie du courriel envoyé par ZeroTier à ses clients (25 décembre 2026)"
    url: "https://discourse.nodered.org/t/unauthorized-access-to-zerotier-systems/102487"
  - title: "ZeroTier — Page d'état du service, bulletin de l'incident"
    url: "https://status.zerotier.com/posts/details/PEAUZTB"
---

## Ce qui s'est passé

**ZeroTier** permet de relier des machines distantes dans un même réseau virtuel chiffré, un peu comme un VPN sans serveur central à installer. Dans la nuit du **24 au 25 décembre 2026**, l'éditeur a prévenu ses clients d'une **intrusion**, détectée le **21 décembre**. L'accès non autorisé aurait eu lieu entre le **18 et le 22 décembre**.

D'après le courriel reproduit par un client et l'article d'IT-Connect, l'attaquant a pu atteindre :

- le réseau interne, des bases de données et une partie des données de facturation ;
- les noms et adresses des administrateurs, ainsi que l'**empreinte de leur mot de passe** s'il y en avait un ;
- potentiellement des dépôts de code.

Le point sensible concerne les **clés des contrôleurs hébergés**. Le contrôleur décide quels appareils appartiennent à un réseau. Avec sa clé, un attaquant pourrait **ajouter une machine**. ZeroTier dit n'avoir aucune preuve que ces clés ont été lues, mais **ne peut pas l'exclure**.

**Limite de vérification** : la page officielle de ZeroTier n'a pas pu être lue. Les faits viennent d'IT-Connect et d'une copie du courriel publiée sur un forum.

## Qui est concerné ?

- Les réseaux gérés par un **contrôleur hébergé par ZeroTier**, le cas le plus courant.
- Les **contrôleurs auto-hébergés** ne semblent pas concernés, selon IT-Connect.

## Pourquoi c'est important pour moi

Ce type d'outil sert souvent à dépanner un serveur ou à relier un lab, parfois sans que l'équipe réseau le sache. Un appareil ajouté en douce se retrouverait **derrière le pare-feu**, au contact direct des machines.

Changer le mot de passe ne suffit pas : selon l'éditeur, seuls les réseaux **créés après l'annonce** utilisent de nouvelles clés. Il faut donc bien recréer les réseaux.

Plus largement, un réseau virtuel ne doit pas valoir confiance totale : garder un pare-feu local et une authentification forte sur chaque service.

Repérer ZeroTier sur une machine Linux et lister les réseaux rejoints :

```bash
systemctl status zerotier-one
sudo zerotier-cli listnetworks
```
