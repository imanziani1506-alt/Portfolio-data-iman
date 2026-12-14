# 📊 Bottleneck – Analyse des performances commerciales et financières

🟠 **Statut du projet : En cours de finalisation**

## 🎯 Contexte et objectif

Dans le cadre d'une mission de Business Intelligence pour
l'entreprise Bottleneck, l'objectif est de concevoir une
solution décisionnelle permettant à la direction et aux
responsables produits de piloter les performances commerciales
et financières de l'entreprise.

Le projet couvre l'ensemble de la chaîne de traitement des
données, depuis leur extraction jusqu'à leur visualisation
dans Power BI.

## 🛠️ Environnement technique

| Domaine | Technologies et outils |
|---|---|
| Base de données | SQLite |
| Extraction des données | ODBC, CSV |
| ETL | Power Query |
| Modélisation | Power BI |
| Calcul des indicateurs | DAX |
| Visualisation | Power BI Desktop |

## 📋 Méthodologie

### 1. Analyse de l'environnement de données

- Analyse de la structure de la base de données SQLite.
- Identification des besoins métier.
- Évaluation de la qualité et de la cohérence des données.
- Identification des anomalies.
- Analyse des contraintes techniques et fonctionnelles.

### 2. Étude comparative des méthodes d'extraction

Comparaison de trois approches afin de déterminer la solution
la plus adaptée aux besoins de l'entreprise.

| Approche | Objectif |
|---|---|
| ODBC | Connexion directe à la base SQLite |
| CSV | Extraction et importation de fichiers |
| ETL avec Power Query | Transformation et automatisation des traitements |

**Critères d'évaluation**

- Performance et temps d'exécution.
- Fiabilité et intégrité des données.
- Facilité de mise en œuvre.
- Automatisation et reproductibilité.
- Maintenance et évolutivité.

### 3. Nettoyage et transformation des données

- Identification et traitement des doublons.
- Gestion des valeurs manquantes.
- Harmonisation des formats et des types de données.
- Correction des incohérences.
- Contrôle de la qualité des données.
- Mise en place de transformations reproductibles avec Power Query.

### 4. Modélisation des données

Conception d'un modèle dimensionnel en constellation,
composé de deux tables de dimensions et de deux tables de faits.

| Table | Fonction |
|---|---|
| Dim_Calendrier | Analyse temporelle |
| Dim_Produit | Analyse par produit et segment |
| Fait_Finance_Vente | Analyse commerciale et financière |
| Fait_Promotion | Analyse des opérations promotionnelles |

#### 🔗 Modèle de données

![Modèle de données](./Modele-de-donnees-.png)

### 5. Création des indicateurs de performance – DAX

- Chiffre d'affaires total.
- Marge commerciale totale et unitaire.
- Taux de marge.
- Évolution mensuelle du chiffre d'affaires.
- Évolution des prix d'achat et de vente.
- Évolution de la marge commerciale.
- Quantités vendues.
- Stock disponible et ruptures de stock.

## 📈 Tableau de bord Power BI

Conception d'un tableau de bord interactif avec navigation
entre les pages, filtres dynamiques et indicateurs de performance.

### 🏠 Synthèse de l'activité commerciale

![Tableau de bord Bottleneck](./Accueil.png)

### Principaux indicateurs observés

Période du 1er octobre 2022 au 30 septembre 2023.

| Indicateur | Valeur |
|---|---:|
| Chiffre d'affaires | 2 412 499,88 € |
| Marge commerciale | 1 108 378,49 € |
| Taux de marge | 84,99 % |
| Quantité totale vendue | 93 633 |
| Stock disponible affiché | 36 316 |
| Produits en rupture de stock | 7 |

*Résultats provisoires en cours de validation.*

### Pages du tableau de bord

| Page | Objectif | Statut |
|---|---|---|
| Accueil | Synthèse des performances | ✅ Réalisée |
| Ventes | Analyse des ventes et du chiffre d'affaires | 🟠 En cours |
| Prix | Évolution des prix d'achat et de vente | À finaliser |
| Rentabilité | Analyse des marges commerciales | À finaliser |
| Stocks | Suivi des stocks et des ruptures | À finaliser |
| Promotion | Analyse des performances promotionnelles | À finaliser |
| Sans alcool | Analyse du segment sans alcool | À finaliser |

## 🧠 Compétences mobilisées

- Analyse des besoins métier.
- Évaluation de solutions techniques.
- Extraction et transformation des données (ETL).
- Contrôle de la qualité des données.
- Modélisation dimensionnelle.
- Création de mesures DAX.
- Data Visualisation.
- Analyse financière et contrôle de gestion.
- Conception d'interfaces interactives.
- Pilotage de la performance et aide à la décision.

---

Projet réalisé dans le cadre de ma formation
Business Intelligence Analyst chez OpenClassrooms.
