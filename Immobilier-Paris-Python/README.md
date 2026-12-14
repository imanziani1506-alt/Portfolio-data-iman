# 🏢 Analyse et estimation du marché immobilier parisien

## 🎯 Objectif du projet

Dans le cadre d'une mission réalisée pour l'entreprise fictive
« Les Plus Beaux Logis de Paris », l'objectif est d'analyser
le marché immobilier parisien, d'estimer la valeur d'un
portefeuille immobilier et de segmenter les biens à l'aide
d'algorithmes de Machine Learning.

## 🛠️ Outils et technologies

- Python
- Pandas
- NumPy
- Matplotlib
- SciPy
- Scikit-learn
- Jupyter Notebook

## 📋 Méthodologie

### 1. Analyse exploratoire des données

- Analyse de 26 196 transactions immobilières.
- Étude des 20 arrondissements de Paris.
- Analyse de l'évolution des prix entre 2017 et 2021.
- Comparaison des prix au m² par type de bien.
- Analyse des corrélations avec le coefficient de Pearson.

### 2. Visualisation des données

#### Évolution du prix moyen au m² des appartements

![Évolution des prix](./appartements.png)

#### Comparaison des prix par type de bien

![Analyse du marché immobilier](./marche.png)

### 3. Machine Learning supervisé — Régression linéaire multiple

- Préparation et encodage des variables explicatives.
- Construction d'un modèle de régression linéaire multiple.
- Séparation des données d'entraînement et de test.
- Comparaison des découpages aléatoire et chronologique.
- Évaluation du modèle avec la MAPE.

### 4. Machine Learning non supervisé — K-Means

- Segmentation de 40 biens immobiliers.
- Création de deux groupes selon le prix au m².
- Interprétation des caractéristiques des groupes.
- Identification des limites de la classification.

## 📊 Principaux résultats

| Indicateur | Résultat |
|---|---:|
| Transactions analysées | 26 196 |
| Biens à valoriser | 275 |
| MAPE – Découpage aléatoire | 8,93 % |
| MAPE – Découpage chronologique | 16,74 % |
| Valorisation estimée Corporate | 98,32 M€ |
| Valorisation estimée Particuliers | 71,24 M€ |
| Valorisation totale estimée | 169,56 M€ |
| Nombre de clusters | 2 |

## 💡 Conclusions et recommandations

Le découpage chronologique reflète davantage les conditions
réelles d'une prévision immobilière, malgré une erreur
plus élevée.

La valorisation du portefeuille au 31 décembre 2022 reste
une estimation fondée sur les données historiques disponibles
jusqu'en 2021.

L'algorithme K-Means permet de distinguer deux groupes de
biens selon leur prix au m². Une validation métier reste
nécessaire pour confirmer leur classification.

## 📂 Livrables

- [Consulter le notebook Python](./Analyse.ipynb)

## 🧠 Compétences mobilisées

- Analyse statistique et exploratoire
- Préparation et transformation des données
- Data Visualisation
- Modélisation prédictive
- Apprentissage supervisé et non supervisé
- Évaluation des performances d'un modèle
- Interprétation des résultats et aide à la décision

---

Projet réalisé dans le cadre de ma formation
Business Intelligence Analyst chez OpenClassrooms.
