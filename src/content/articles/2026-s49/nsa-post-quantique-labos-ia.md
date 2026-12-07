---
title: "Cryptographie : après des découvertes d'Anthropic et d'OpenAI, la NSA presse le passage au post-quantique"
date: 2026-12-05
summary: "Le 2 décembre, la NSA a recommandé une transition immédiate vers la cryptographie post-quantique. Le 5 décembre, Anthropic et OpenAI ont confirmé que leurs chercheurs avaient trouvé, avec des modèles non publiés, des faiblesses dans une partie de la cryptographie qui protège Internet. Les algorithmes ne sont pas nommés et la menace n'est pas présentée comme immédiate."
category: ia
importance: moyen
score:
  impact: 3
  urgence: 2
  perimetre: 4
  pertinence: 2
tags: ["cryptographie", "post-quantique", "NSA", "Anthropic", "OpenAI", "TLS"]
actions:
  - type: surveiller
    detail: "Suivre les recommandations de l'ANSSI et des éditeurs (navigateurs, OpenSSL, Windows) sur la cryptographie post-quantique."
  - type: tester
    detail: "Commencer un inventaire des usages de la cryptographie dans l'infrastructure (certificats TLS, clés SSH, VPN) avec leurs algorithmes, pour préparer une migration."
sources:
  - title: "Anthropic — Joint statement on recent advances in cryptography (5 décembre 2026)"
    url: "https://www.anthropic.com/news/joint-statement-cryptography"
  - title: "BleepingComputer — Anthropic, OpenAI confirm flaws in cryptography securing the internet (5 décembre 2026)"
    url: "https://www.bleepingcomputer.com/news/security/anthropic-openai-confirm-flaws-in-cryptography-securing-the-internet/"
  - title: "IT-Connect — Chiffrement : alertée par des labos d'IA, la NSA demande d'accélérer le passage au post-quantique (3 décembre 2026)"
    url: "https://www.it-connect.fr/nsa-post-quantique-ia-decouvertes-chiffrement/"
---

## Ce qui s'est passé

Le **2 décembre 2026**, la **NSA** (agence américaine du renseignement technique) a recommandé une **transition immédiate vers la cryptographie post-quantique** (PQC), c'est-à-dire vers des algorithmes conçus pour résister aux futurs ordinateurs quantiques. La recommandation vise d'abord les systèmes de sécurité nationale américains.

Le **5 décembre**, **Anthropic** et **OpenAI** ont publié une déclaration commune. Leurs chercheurs, en testant des modèles d'IA non encore publiés, ont **chacun de leur côté** trouvé des faiblesses dans une partie de la cryptographie utilisée sur Internet. Ces faiblesses se trouvent dans les mathématiques sous-jacentes et ont toujours existé ; elles ont été signalées au gouvernement américain.

Points importants de la déclaration :

- les **algorithmes concernés ne sont pas nommés**, et les détails techniques sont volontairement retenus ;
- les **standards post-quantiques du NIST ne sont pas touchés**, car ils reposent sur d'autres bases mathématiques ;
- ce n'est **pas une menace immédiate** pour le public ;
- les deux entreprises avancent leur propre migration au **premier semestre 2027**.

Des rumeurs circulent sur l'algorithme visé (courbes elliptiques, P-256) : **rien n'est confirmé** par les entreprises ni par les autorités.

## Qui est concerné ?

Potentiellement tout ce qui repose sur de la cryptographie à clé publique : **TLS**, **SSH**, **VPN**, signatures de code, certificats. Mais tant que les algorithmes ne sont pas connus, aucune action corrective précise n'est possible.

## Pourquoi c'est important pour moi

C'est un tournant : l'IA n'est plus seulement un outil pour trouver des bugs dans du code, elle aurait aussi trouvé des faiblesses dans les **fondations mathématiques** de la sécurité. Il n'y a rien à patcher aujourd'hui, mais la migration post-quantique, longtemps vue comme un sujet lointain, devient concrète.

La première étape, utile de toute façon, est l'**inventaire** : savoir quels certificats, clés SSH et tunnels VPN utilisent quels algorithmes.

## Vérification rapide

```bash
# Algorithme de la clé d'un certificat TLS
openssl x509 -in certificat.pem -noout -text | grep "Public Key Algorithm"
# Types de clés d'hôte SSH d'un serveur
ssh-keyscan -t rsa,ecdsa,ed25519 serveur.exemple.local
```
