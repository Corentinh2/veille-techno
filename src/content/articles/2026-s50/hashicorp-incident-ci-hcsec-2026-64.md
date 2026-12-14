---
title: "HashiCorp : intrusion dans les systèmes d'intégration continue, HCP Terraform suspendu"
date: 2026-12-07
summary: "HashiCorp a détecté le 5 décembre une activité malveillante dans ses systèmes d'intégration continue (bulletin HCSEC-2026-64). Le 9 décembre, l'éditeur a ajouté un accès non autorisé à HCP Terraform, son service cloud, suspendu depuis. Les versions publiées de Terraform, Vault et des principaux providers ont été vérifiées comme authentiques, mais l'enquête n'est pas terminée."
category: infra-cloud-devops
importance: eleve
score:
  impact: 3
  urgence: 3
  perimetre: 4
  pertinence: 5
tags: ["HashiCorp", "Terraform", "Vault", "HCP Terraform", "chaîne d'approvisionnement", "CI/CD"]
actions:
  - type: surveiller
    detail: "Suspendre temporairement les mises à jour automatiques de Terraform, des providers et des autres outils HashiCorp, comme le recommande l'éditeur, et suivre les mises à jour du bulletin HCSEC-2026-64."
  - type: tester
    detail: "Vérifier que chaque projet Terraform utilise un fichier de verrouillage des dépendances (.terraform.lock.hcl) versionné dans Git, et ne télécharger les binaires et providers que depuis les canaux officiels."
  - type: surveiller
    detail: "Pour les comptes HCP Terraform : contrôler les journaux d'activité, rechercher les indicateurs publiés par HashiCorp et prévoir la rotation des jetons et identifiants cloud enregistrés dans les espaces de travail."
sources:
  - title: "HashiCorp Discuss — HCSEC-2026-64 : Security Update Regarding HashiCorp CI Systems (7 décembre 2026, mis à jour le 11)"
    url: "https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-11-2026/78844"
---

## Ce qui s'est passé

Le **5 décembre 2026**, HashiCorp a repéré une **activité malveillante** dans ses systèmes d'**intégration continue** (CI), ceux qui compilent, signent et publient ses logiciels. L'éditeur a publié le bulletin **HCSEC-2026-64** le **7 décembre**, puis l'a complété plusieurs fois :

- **8 décembre** : pas de trace d'une compromission de la clé qui signe les versions, ni de signature de version non autorisée entre le 4 et le 8 décembre. HashiCorp précise que **l'enquête globale n'est pas terminée**.
- **9 décembre** : un **accès non autorisé à HCP Terraform** (l'ancien Terraform Cloud) a été découvert. Un « petit sous-ensemble » de clients est touché et a été prévenu directement. **Le service est suspendu**, et l'était toujours le 11 décembre.
- **11 décembre** : nouvelle mise à jour sur HCP Terraform.

## Qui est concerné ?

Selon HashiCorp :

- **Pas touchés** : les versions autohébergées de Terraform, Vault, Packer, Boundary, Consul et Nomad. Les binaires publiés sur releases.hashicorp.com ont été **vérifiés comme authentiques**, de même que les **providers Terraform maintenus par HashiCorp** (dont AWS, Azure et GCP) et les plugins Vault.
- **Hors périmètre** : les providers communautaires ou tiers, que HashiCorp ne vérifie pas.
- **Touchés** : les clients **HCP Terraform** concernés par l'accès non autorisé ; tous les utilisateurs du service subissent la suspension.

## Pourquoi c'est important pour moi

Terraform est au cœur de mon outillage. Ce type d'incident vise la **chaîne d'approvisionnement** : si un attaquant pouvait publier une fausse version d'un provider, tous ceux qui se mettent à jour automatiquement l'installeraient. Les recommandations de HashiCorp sont des bonnes pratiques à garder en permanence :

- **verrouiller les dépendances** avec le fichier `.terraform.lock.hcl`, qui enregistre les empreintes des providers ;
- ne pas faire de **mises à jour automatiques** des outils et providers ;
- n'utiliser que les **canaux officiels** (Terraform Registry, releases.hashicorp.com).

Pour ceux qui utilisent HCP Terraform, les espaces de travail contiennent souvent des **identifiants cloud** : il faut envisager leur rotation dès que HashiCorp en donne les modalités.

## Vérifier

```bash
# Le fichier de verrouillage est-il présent et suivi par Git ?
git ls-files .terraform.lock.hcl
# Enregistrer les empreintes pour toutes les plateformes utilisées
terraform providers lock -platform=linux_amd64 -platform=windows_amd64
```
