# DATAImmo – Création et exploitation d'une base de données immobilière avec SQL

## Présentation du projet

Ce projet consiste à concevoir et exploiter une base de données immobilière afin de structurer, organiser et analyser des données relatives aux biens immobiliers et à leurs ventes.

L'objectif est de mettre en pratique le langage SQL à travers la création et l'utilisation d'une base de données relationnelle.

## Objectifs

- Structurer des données immobilières dans une base de données relationnelle.
- Organiser les informations en plusieurs tables.
- Comprendre et mettre en place les relations entre les tables.
- Importer et exploiter des fichiers CSV.
- Interroger une base de données à l'aide de requêtes SQL.

## Structure de la base de données

La base de données DATAImmo est organisée autour de quatre tables :

| Table | Description |
|---|---|
| REGION | Informations relatives aux régions |
| COMMUNES | Informations relatives aux communes |
| BIEN | Informations sur les biens immobiliers |
| VENTE | Informations relatives aux transactions immobilières |

Les relations entre les tables suivent cette organisation :

`REGION → COMMUNES → BIEN → VENTE`

## Outils et technologies

- **SQL** : interrogation et exploitation des données.
- **SQLite** : gestion de la base de données.
- **SQLiteStudio** : manipulation et consultation de la base.
- **PostgreSQL / pgAdmin 4** : environnement de travail SQL.
- **Excel et CSV** : préparation et organisation des données.

## Organisation du dépôt

- `DATAImmo.db` : base de données SQLite.
- `Region.csv` : données des régions.
- `Communes.csv` : données des communes.
- `Biens.csv` : données des biens immobiliers.
- `Ventes.csv` : données des ventes.
- `documentation/` : documentation du projet et dictionnaire de données.

## Compétences mobilisées

- Modélisation et structuration de données relationnelles.
- Gestion de bases de données.
- Langage SQL.
- Organisation et importation de données.
- Compréhension des relations entre tables.
- Exploitation de données immobilières.

## Contexte de formation

Projet réalisé dans le cadre de la formation Data Analyst OpenClassrooms, à travers une mise en situation professionnelle permettant de développer des compétences techniques et méthodologiques.

---

*Projet réalisé dans le cadre de mon parcours de formation Data Analyst.*
