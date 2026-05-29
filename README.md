# Analyse du comportement client et segmentation RFM

## Présentation du projet

Ce projet vise à analyser le comportement des clients d'une plateforme e-commerce afin de mieux comprendre leurs habitudes d'achat, leur fidélité et leur contribution aux revenus de l'entreprise.

L'analyse a été réalisée à partir du dataset Olist en utilisant SQL, DuckDB, Python et Looker Studio.

## Contexte et objectifs

L'objectif principal est d'explorer les données clients afin d'identifier les profils les plus rentables, les clients fidèles, les clients inactifs et les segments ayant le plus d'impact sur la performance commerciale.

## Questions d'affaires

Cette analyse vise à répondre aux questions suivantes :

- Quels sont les clients les plus rentables ?
- Quels sont les clients qui commandent le plus souvent ?
- Quels sont les clients les plus fidèles ?
- Quels clients sont devenus inactifs ?
- Quelle est la proportion de clients ayant effectué une seule commande ?
- Quels segments génèrent le plus de revenus ?
- Dans quelles villes se trouvent les meilleurs clients ?
- Quels clients présentent les meilleurs niveaux de satisfaction ?

## Technologies utilisées

- Python
- SQL
- DuckDB
- Pandas
- Jupyter Notebook
- Looker Studio

## Structure du projet

```text
Projet_2_Analyse_Clients_RFM
│
├── data_raw/
├── data_clean/
├── dashboard/
├── notebooks/
│   ├── 01_init_duckdb.ipynb
│   ├── 02_exploration_clients.ipynb
│   └── 03_segmentation_rfm.ipynb
│
├── sql/
│   └── init_duckdb.sql
│
└── README.md
```

## Données utilisées

L'analyse repose sur plusieurs tables du dataset Olist :

| Table | Description |
|---------|-------------|
| customers | Informations sur les clients |
| orders | Historique des commandes |
| payments | Informations sur les paiements |
| reviews | Avis et évaluations des clients |
| order_items | Produits présents dans les commandes |
| products | Catalogue des produits |

## Analyse exploratoire

Le notebook 02_exploration_clients.ipynb permet d'explorer le comportement des clients et de répondre aux différentes questions d'affaires.

Les analyses réalisées comprennent notamment :

- Le calcul du nombre total de clients uniques.
- L'identification des clients générant le plus de revenus.
- L'analyse des clients les plus actifs en nombre de commandes.
- Le calcul du panier moyen par client.
- La détection des clients inactifs depuis plus de six mois.
- L'identification des clients les plus fidèles.
- L'évaluation de la proportion de clients n'ayant commandé qu'une seule fois.
- L'analyse géographique des revenus par ville.
- L'étude des segments de clientèle les plus rentables.
- L'analyse de la satisfaction client à partir des avis laissés.

## Segmentation RFM

Le notebook 03_segmentation_rfm.ipynb met en place une segmentation RFM basée sur trois indicateurs :

### Recency

Nombre de jours écoulés depuis la dernière commande du client.

### Frequency

Nombre total de commandes effectuées par le client.

### Monetary

Montant total dépensé par le client.

À partir de ces indicateurs, les clients sont classés dans plusieurs catégories :

- VIP
- Fidèle
- Prometteur
- À risque
- Perdu
- Standard

Cette segmentation permet d'identifier rapidement les groupes de clients les plus importants pour l'entreprise.

## Dashboard

Les données préparées ont été intégrées dans Looker Studio afin de construire un tableau de bord interactif composé de plusieurs sections :

- Vue d'ensemble des indicateurs clés
- Analyse des clients
- Analyse géographique
- Segmentation RFM
- Satisfaction client

Les principaux indicateurs suivis sont :

- Nombre de clients
- Revenus générés
- Panier moyen
- Fréquence d'achat moyenne
- Répartition des segments clients
- Niveau de satisfaction

### Aperçu du dashboard

Ajouter ici quelques captures d'écran des différentes pages du dashboard.

## Compétences démontrées

- Analyse exploratoire de données
- SQL avancé (JOIN, GROUP BY, HAVING, CTE)
- Manipulation de données avec Pandas
- Utilisation de DuckDB
- Création d'indicateurs de performance (KPI)
- Segmentation RFM
- Analyse du comportement client
- Visualisation de données avec Looker Studio
- Storytelling orienté affaires

## Résultats obtenus

Cette analyse permet notamment de :

- Identifier les clients les plus rentables.
- Détecter les clients à risque d'abandon.
- Mesurer le niveau de fidélisation.
- Comprendre la répartition géographique des revenus.
- Comparer la performance des différents segments de clientèle.
- Suivre la satisfaction client à partir des évaluations laissées après achat.

## Améliorations possibles

Plusieurs pistes d'amélioration peuvent être envisagées :

- Automatisation du calcul du score RFM.
- Analyse prédictive du churn client.
- Développement d'un système de recommandation produit.
- Segmentation avancée basée sur le machine learning.
- Déploiement du projet dans Power BI.
- Actualisation automatique des données.

## Auteur

Marc Loïc Yoba Manengs

Projet réalisé dans le cadre de mon parcours de formation en analyse de données afin de développer mes compétences en SQL, Python, modélisation de données et création de tableaux de bord décisionnels.
