---
title: "Proxmox VE 9.3 : la gestion des SAN arrive dans l'interface web"
date: 2026-11-25
summary: "Proxmox a publié le 25 novembre la version 9.3 de son hyperviseur, basée sur Debian 13.8 et le noyau Linux 7.0. Elle met l'accent sur le stockage d'entreprise : gestion centralisée du multipath, assistant pour les LUN iSCSI, Fibre Channel et NVMe-oF, et snapshots sur LVM partagé désormais pris en charge en production."
category: infra-cloud-devops
importance: moyen
score:
  impact: 2
  urgence: 1
  perimetre: 3
  pertinence: 5
tags: ["Proxmox VE", "hyperviseur", "SAN", "iSCSI", "LVM", "Ceph"]
actions:
  - type: tester
    detail: "Mettre à jour d'abord un nœud de test ou de labo par APT, puis vérifier les VM, le stockage et la haute disponibilité avant de passer au cluster de production."
  - type: tester
    detail: "Sur un stockage LVM partagé (iSCSI ou FC), tester l'option « Allow Snapshots as Volume-Chain » sur une VM non critique."
sources:
  - title: "Proxmox — Proxmox Virtual Environment 9.3 with focus on improved Enterprise storage experience"
    url: "https://www.proxmox.com/en/about/company-details/press-releases/proxmox-virtual-environment-9-3"
---

## Ce qui s'est passé

Le **25 novembre 2026**, Proxmox a publié **Proxmox VE 9.3**. Cette version repose sur **Debian 13.8 « Trixie »** avec le **noyau Linux 7.0** par défaut, et un noyau 7.3 en option. Elle embarque **QEMU 11.1**, **LXC 7.0**, **ZFS 2.4** et **Ceph Tentacle 20.2**. Ceph Umbrella 21.2 est disponible en préversion technique.

Les nouveautés portent surtout sur le **stockage en baie (SAN)** :

- une vue **SAN à l'échelle du cluster** affiche l'état des chemins multiples (multipath) vers chaque LUN, sur tous les nœuds ;
- un **assistant** configure le multipath et crée un stockage LVM partagé sur des LUN **iSCSI**, **Fibre Channel** ou **NVMe over Fabrics**, directement depuis l'interface web ;
- les **snapshots** sur LVM « épais », y compris partagé sur SAN, sont désormais **pris en charge en production** ;
- les modules de stockage tiers se configurent dans l'interface web.

Autres ajouts notables : un **mode maintenance HA** par nœud accessible dans l'interface, un journal des accès à l'API et un historique APT consultables, et une configuration du **bond et du VLAN de gestion** dès l'installation.

## Qui est concerné ?

Tous les utilisateurs de Proxmox VE 9. Selon Proxmox, la mise à jour se fait par le gestionnaire de paquets **APT**, comme une mise à jour ordinaire. Le communiqué ne détaille pas le chemin de migration depuis la version 8 : il faut s'appuyer sur la documentation officielle de mise à niveau.

## Pourquoi c'est important pour moi

Le stockage partagé sur baie était un des points où Proxmox restait en retrait face à VMware : configuration du multipath en ligne de commande, pas de snapshots sur LVM partagé. Ces deux freins sont levés.

Pour une entreprise qui sort de VMware et veut **garder sa baie iSCSI ou FC existante**, Proxmox devient une option plus réaliste. C'est un argument utile dans les projets de migration que je pourrais rencontrer.

## Vérification rapide

```bash
pveversion -v | head -n 5
multipath -ll        # état des chemins vers les LUN
```
