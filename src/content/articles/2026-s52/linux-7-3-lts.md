---
title: "Linux 7.3 devient le noyau à support long 2026, avec une fin prévue en octobre 2028"
date: 2026-12-22
summary: "Le noyau Linux 7.3 est confirmé comme version à support long (LTS) de l'année 2026, avec une maintenance prévue jusqu'en octobre 2028. Linux 7.4 est sorti le 20 décembre. Les branches 5.15 et 5.10 sont désormais en fin de vie."
category: reseau-os
importance: moyen
score:
  impact: 1
  urgence: 1
  perimetre: 3
  pertinence: 4
tags: ["Linux", "noyau", "LTS", "cycle de vie"]
actions:
  - type: surveiller
    detail: "Faire l'inventaire des noyaux utilisés et repérer les branches 5.10 et 5.15 installées hors du support d'une distribution."
sources:
  - title: "kernel.org — Active kernel releases"
    url: "https://www.kernel.org/category/releases.html"
  - title: "Linuxiac — Linux 7.3 Officially Confirmed as the 2026 LTS Kernel (22 décembre 2026)"
    url: "https://linuxiac.com/linux-7-3-officially-confirmed-as-the-2026-lts-kernel/"
  - title: "kernelnewbies.org — Linux 7.4"
    url: "https://kernelnewbies.org/Linux_7.4"
---

## Ce qui s'est passé

Le **22 décembre 2026**, le noyau **Linux 7.3**, sorti le 18 octobre, a été confirmé comme version **LTS** (*Long Term Support*, support long) de l'année. C'est la première de la série 7.x. Le site kernel.org prévoit sa maintenance jusqu'en **octobre 2028**, par Greg Kroah-Hartman et Sasha Levin.

Deux jours plus tôt, le **20 décembre**, est sortie la version **7.4**. C'est une version ordinaire, remplacée dès la suivante. Parmi ses nouveautés : des entrées-sorties plus directes pour les disques NVMe, des améliorations d'eBPF (petits programmes exécutés dans le noyau) et un pilote qui aide les VM à gérer la concurrence pour le processeur.

## Les branches LTS actives

| Branche | Sortie | Fin prévue |
|---|---|---|
| 7.3 | octobre 2026 | octobre 2028 |
| 6.18 | novembre 2025 | décembre 2028 |
| 6.12 | novembre 2024 | décembre 2028 |
| 6.6 | octobre 2023 | décembre 2027 |
| 6.1 | décembre 2022 | décembre 2027 |

Les branches **5.15** et **5.10** sont marquées en **fin de vie** sur kernel.org, avec une dernière version datée du 1er décembre 2026. Fait notable : la 7.3 s'arrêterait **avant** la 6.18 et la 6.12. Ces dates sont des prévisions et peuvent être prolongées.

## Qui est concerné ?

Surtout ceux qui choisissent eux-mêmes leur noyau : systèmes embarqués, équipements réseau, noyaux compilés à la main. Avec **Debian, Ubuntu ou RHEL**, c'est la distribution qui maintient son noyau, selon son propre calendrier. Un Ubuntu 22.04 en noyau 5.15 continue donc de recevoir les correctifs de Canonical.

## Pourquoi c'est important pour moi

Le numéro affiché par une machine ne suffit pas à dire si elle est à jour : il faut regarder **qui** maintient ce noyau. Pour un choix durable hors distribution, la 6.18 offre aujourd'hui un horizon un peu plus long que la 7.3.

```bash
# Noyau en cours d'exécution et distribution
uname -r
grep PRETTY_NAME /etc/os-release

# Paquets de noyau installés (Debian, Ubuntu)
dpkg -l 'linux-image-*' | grep '^ii'
```
