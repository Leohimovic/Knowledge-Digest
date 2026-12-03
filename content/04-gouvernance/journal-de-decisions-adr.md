---
title: "Le journal de décisions (ADR) : garder le « pourquoi »"
type: article
theme: Gouvernance
tags: [decisions, adr, startups, petites-equipes, memoire-organisationnelle]
date: 2026-12-04
status: publié
lang: fr
---

# Le journal de décisions (ADR) : garder le « pourquoi »

> **En bref** : un ADR est une fiche courte qui consigne une décision importante, son contexte, les options envisagées et ses conséquences. Une fiche ne se modifie jamais : si la décision change, une nouvelle fiche remplace l'ancienne. C'est l'un des outils de gestion des connaissances les plus rentables pour une startup ou une petite équipe.

## Le problème : la dette de connaissance

Dans une jeune entreprise, les décisions se prennent vite, à l'oral, en réunion ou dans un fil de discussion. Quelques mois plus tard, personne ne se souvient exactement de leurs raisons. On refait des débats déjà tranchés, on revient sur un choix sans savoir ce qu'il protégeait, et quand une personne clé quitte l'équipe, son raisonnement part avec elle.

C'est une **dette de connaissance** : comme la dette technique, elle ne se voit pas au quotidien, mais elle finit toujours par se payer.

Ce qui se perd le plus vite n'est pas le « comment » (le code, les outils et les process le portent en partie) mais le **« pourquoi »** : le contexte, les contraintes du moment et les options écartées.

## D'où vient l'ADR

ADR signifie *Architecture Decision Record*. Le format a été proposé en 2011 par Michael Nygard dans un article de blog intitulé *Documenting Architecture Decisions*. Il cherchait une façon légère de documenter l'architecture dans des projets agiles, où les décisions se prennent au fil de l'eau plutôt qu'en une fois au démarrage.

Le format s'est largement diffusé dans les équipes de développement. ThoughtWorks l'a recommandé dans son *Technology Radar*, et plusieurs variantes sont apparues depuis, dont **MADR** (*Markdown Architectural Decision Records*), qui ajoute notamment une section sur les options envisagées.

## La structure d'une fiche

Le modèle d'origine compte cinq sections. Nous recommandons d'y ajouter les options envisagées, qui sont précisément ce qui se perd le plus vite.

| Section | Ce qu'on y écrit |
|---|---|
| **Titre** | La décision elle-même, en une phrase : « Nous passons à la facturation annuelle », et non « Décision sur la facturation ». |
| **Contexte** | La situation et les contraintes au moment de décider, décrites comme des faits. |
| **Options envisagées** | Toutes les pistes étudiées, y compris celles qu'on a écartées, et pourquoi. |
| **Décision** | Ce qui a été choisi, idéalement en une phrase qui commence par « Nous… ». |
| **Conséquences** | Ce que la décision rend plus facile ou plus difficile, en listant aussi les inconvénients acceptés. |
| **Statut** | Proposée, acceptée, dépréciée ou remplacée par une autre fiche. |

## Les deux règles qui en font un outil de KM

**1. Une fiche ne se modifie jamais.**
Si la décision change, on ne réécrit pas l'ancienne fiche : on en crée une nouvelle, et l'ancienne passe au statut « remplacée par ADR-XXX ». On conserve ainsi l'historique complet du raisonnement, et pas seulement l'état actuel. Six mois plus tard, on peut comprendre pourquoi on a changé d'avis.

**2. Les fiches vivent là où se fait le travail.**
Dans les équipes tech, ce sont des fichiers Markdown rangés dans le dépôt de code, à côté de ce qu'ils expliquent. Ailleurs, le bon emplacement est l'espace que l'équipe ouvre déjà tous les jours, pas un outil à part que personne ne consulte.

## Pas seulement pour la tech

Le format fonctionne pour toute décision structurante :

- choix d'un fournisseur ou d'un outil ;
- changement de prix ou d'offre ;
- abandon d'une fonctionnalité ;
- règle d'organisation interne (télétravail, rituels, outils de communication) ;
- arbitrage de recrutement ou de priorités.

## Exemple

```markdown
# ADR-004 : Nous ne proposons plus que l'abonnement annuel

Statut : Remplacée par ADR-007 (septembre 2025)
Date : mars 2025

## Contexte
Le churn sur l'offre mensuelle est élevé et la trésorerie est tendue
jusqu'à la prochaine levée.

## Options envisagées
- Garder le mensuel seul : écarté, le churn met la trésorerie en danger.
- Proposer mensuel + annuel avec remise : écarté, trop complexe à gérer
  avec l'outil de facturation actuel.
- Annuel uniquement : retenu.

## Décision
Nous ne proposons plus que l'abonnement annuel.

## Conséquences
- Trésorerie sécurisée sur 12 mois.
- Moins de conversions attendues sur les petits clients.
- À réévaluer après le changement d'outil de facturation.
```

## Mettre en place un journal de décisions dans une petite équipe

1. **Choisir un emplacement unique** : un dossier partagé, une page de wiki ou le dépôt de code.
2. **Numéroter les fiches** dans l'ordre (ADR-001, ADR-002…) pour pouvoir les citer facilement.
3. **Fixer un seuil** : on écrit une fiche pour toute décision difficile à défaire, coûteuse, ou qui a fait débat.
4. **Écrire au moment de décider**, pas après. Dix minutes suffisent.
5. **Désigner un responsable** du journal, qui vérifie que les statuts sont à jour.
6. **S'en servir à l'onboarding** : lire les dix dernières fiches est l'un des moyens les plus rapides de comprendre une équipe.

## Pour aller plus loin

- Michael Nygard, *Documenting Architecture Decisions* (2011) : https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions
- Martin Fowler, *Architecture Decision Record* : https://martinfowler.com/bliki/ArchitectureDecisionRecord.html
- Ressources et modèles, dont MADR : https://adr.github.io
