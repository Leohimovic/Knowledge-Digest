---
title: "Le bus factor : mesurer la concentration des connaissances"
type: article
theme: Fondamentaux
tags: [bus-factor, truck-factor, risque, connaissance-tacite, startups, petites-equipes, memoire-organisationnelle]
date: 2026-12-06
status: publié
lang: fr
---

# Le bus factor : mesurer la concentration des connaissances

> **En bref** : le bus factor (ou *truck factor*) désigne le nombre minimum de personnes qu'il suffirait de perdre pour qu'un projet ou une activité soit bloqué. Né dans le développement logiciel, le concept est un indicateur simple de la concentration des connaissances dans une équipe. Un bus factor de 1 signale une connaissance critique détenue par une seule personne.

## Définition

Le bus factor mesure le **risque lié à la concentration des connaissances** au sein d'une équipe. Il répond à une question volontairement brutale : combien de personnes faudrait-il voir disparaître du jour au lendemain, renversées par un bus, pour que le projet ne puisse plus avancer ?

Dans la pratique, il ne s'agit évidemment pas d'accidents, mais de toutes les formes de départ : démission, congé long, mobilité interne, maladie, ou simple indisponibilité au mauvais moment.

Deux conditions doivent être réunies pour qu'une personne « compte » dans le bus factor :

- elle détient une connaissance **critique** pour l'activité ;
- cette connaissance n'est **partagée par personne d'autre**.

Plus le bus factor est élevé, plus l'équipe est résiliente. Un bus factor de 1 est la situation la plus fragile.

## Origines du concept

L'expression vient de la culture du développement logiciel des années 1990. On cite souvent un message de 1994 sur la liste de diffusion du langage Python, qui se demandait ce qu'il adviendrait du langage si son créateur, Guido van Rossum, était renversé par un bus. À la même époque, la communauté *Extreme Programming* (XP) popularise l'expression *truck factor* pour défendre la propriété collective du code et la programmation en binôme.

Le concept est ensuite formalisé par la recherche en génie logiciel. En 2010, Zazworka et ses coauteurs proposent l'une des premières méthodes de calcul, en modélisant les liens entre développeurs et fichiers de code. En 2016, Avelino et ses coauteurs proposent une nouvelle approche appliquée aux 133 projets les plus populaires de GitHub : **65 % d'entre eux ont un truck factor inférieur ou égal à 2**. Même des projets très utilisés reposent donc sur une poignée de personnes.

Une étude ultérieure des mêmes auteurs (2019) sur près de 2 000 projets open source montre que 16 % d'entre eux ont été abandonnés après le départ de leurs développeurs clés, et que seule une partie a survécu grâce à l'arrivée de nouveaux mainteneurs.

## Lecture KM : pourquoi le savoir se concentre

Du point de vue de la gestion des connaissances, le bus factor rend visible un phénomène bien documenté : la **perte de connaissances organisationnelles** lors des départs.

Plusieurs mécanismes expliquent cette concentration :

- **La connaissance tacite.** Michael Polanyi (*The Tacit Dimension*, 1966) a montré que « nous savons plus que nous ne pouvons dire ». Une partie du savoir-faire (jugement, intuition, connaissance des clients) se formalise mal et reste attachée aux personnes.
- **La spécialisation de fait.** Dans une petite équipe, chacun prend naturellement en charge un domaine. Avec le temps, personne d'autre ne s'y aventure.
- **L'urgence permanente.** Documenter ou former un collègue paraît moins prioritaire que livrer. La dette de connaissance s'accumule sans être visible.
- **Le « héros ».** Certaines personnes deviennent le point de passage obligé de toutes les questions, ce qui renforce encore leur position.

Le modèle SECI de Nonaka et Takeuchi (1995) offre un cadre utile pour agir : réduire le bus factor revient à organiser la **socialisation** (transmission du tacite par l'expérience partagée) et l'**externalisation** (formalisation de ce qui peut l'être).

## Limites de la mesure

Le bus factor est un indicateur parlant, mais il faut le manier avec prudence :

- **Les calculs automatisés mesurent la paternité, pas la connaissance.** En génie logiciel, on compte qui a écrit quel code. Or avoir écrit un fichier ne signifie pas être le seul à le comprendre.
- **Hors du logiciel, la mesure est qualitative.** Dans une PME ou une startup, le bus factor s'estime par entretien et cartographie, pas par un algorithme.
- **Il ne dit rien de la criticité.** Un bus factor de 1 sur une tâche secondaire est acceptable ; sur la relation avec le premier client, il ne l'est pas.
- **L'objectif n'est pas l'interchangeabilité.** Chercher à rendre chacun remplaçable nie la valeur de l'expertise. Il s'agit de sécuriser les connaissances critiques, pas d'uniformiser les profils.

## Évaluer le bus factor de son équipe

Une méthode simple, adaptée aux petites structures :

1. **Lister les activités et savoirs critiques** : clients clés, processus de facturation, accès techniques, relations fournisseurs, raisons des décisions structurantes.
2. **Pour chacun, noter qui sait faire** de façon autonome, et non qui « a déjà vu faire ».
3. **Croiser concentration et criticité** : les savoirs à la fois critiques et détenus par une seule personne sont la priorité.
4. **Valider avec le test des vacances** : si cette personne part deux semaines sans téléphone, qu'est-ce qui bloque ?

## Augmenter le bus factor

| Levier | Ce qu'il traite | Exemples |
|---|---|---|
| **Formaliser** | Le savoir explicite | Procédures courtes, [[journal-de-decisions-adr\|journal de décisions]], FAQ internes |
| **Transmettre** | Le savoir tacite | Binômage, shadowing, rotation sur les sujets critiques |
| **Partager les accès** | Les dépendances techniques | Comptes partagés gérés, coffre-fort de mots de passe, documentation des accès |
| **Tester** | La résilience réelle | Test des vacances, reprise d'un sujet par un collègue pendant une semaine |

L'enjeu n'est pas de documenter davantage, mais de documenter **ce que l'organisation ne peut pas se permettre de perdre**.

## Pour aller plus loin

- Avelino, G., Passos, L., Hora, A., Valente, M. T. (2016). *A Novel Approach for Estimating Truck Factors*. International Conference on Program Comprehension (ICPC). https://arxiv.org/abs/1604.06766
- Avelino, G., Constantinou, E., Valente, M. T., Serebrenik, A. (2019). *On the abandonment and survival of open source projects: An empirical investigation*. ESEM. https://arxiv.org/abs/1906.08058
- Zazworka, N., Stapel, K., Shull, F., Basili, V., Schneider, K. (2010). *Are developers complying with the process: an XP study*. ESEM.
- Polanyi, M. (1966). *The Tacit Dimension*. University of Chicago Press.
- Nonaka, I., Takeuchi, H. (1995). *The Knowledge-Creating Company*. Oxford University Press.
