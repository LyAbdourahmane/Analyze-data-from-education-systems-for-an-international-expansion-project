#  Expansion Internationale — Stratégie guidée par la Data

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)  
![Poetry](https://img.shields.io/badge/Poetry-dependencies-brightgreen?logo=poetry)  
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)  
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)  

## Objectif
L’entreprise **academy** (EdTech) envisage une expansion internationale.  
La mission confiée consistait à analyser les données d’éducation de la **Banque mondiale** pour identifier les pays à fort potentiel et évaluer leur attractivité pour nos services numériques destinés à un public **lycée & université**.  

Les livrables incluent :  
- Nettoyage et fiabilisation des jeux de données,  
- Sélection des indicateurs et années pertinentes,  
- Construction d’une matrice pays × indicateurs,  
- Réduction de la redondance par corrélations,  
- Création d’un score composite de modernisation/attractivité,  
- Shortlist de pays à cibler,  
- Support de présentation pour l’équipe dirigeante.  

---

## Structure du projet
```

.
├── donnéesIssue1/         # sorties du notebook 1 (nettoyage pays, tables filtrées)
├── donnéesIssue2/         # sorties du notebook 2 (indicateurs et années filtrés)
├── projet\_python\_dataset/ # données brutes Banque mondiale
├── poetry/                # gestion d'environnement et dépendances
├── Partie\_1.ipynb         # Nettoyage des jeux de données
├── Partie\_2.ipynb         # Sélection d’indicateurs et années
├── Partie\_3.ipynb         # Analyses, corrélations, scoring et shortlist
├── Expansion-Internationale-Strategie-Guidee-par-la-Data.pdf # Présentation finale
└── README.md              # Documentation du projet

````

---

## Données analysées
Sources : **World Bank — Education Statistics (EdStats)**  
- `EdStatsCountry` (886 930 lignes, 70 colonnes) : métadonnées pays.  
- `EdStatsSeries` (3 665 indicateurs initiaux) : définitions et catégories.  
- `EdStatsData` (643 638 lignes, 5 colonnes) : observations pays × indicateurs × années.  
- `EdStatsCountry-Series` & `EdStatsFootNote` : tables auxiliaires.  

Période couverte : **1970 – 2100**.  
Après nettoyage, l’analyse s’est concentrée sur la période **2010–2015** pour maximiser la complétude.  

---

## Méthodologie

### 1. Nettoyage des pays et tables
- Suppression des *faux pays* (zones géographiques, agrégats, organisations).  
- Correction d’anomalies (codes ISO pour la Namibie, Kosovo, etc.).  
- Fiabilisation par **inner join** avec la table `Country` nettoyée.  

### 2. Sélection des indicateurs & années
- Réduction des **3 665 indicateurs → 1 771** en filtrant par **7 catégories clés** alignées avec l’expansion EdTech.  
- Suppression des années futures ou peu renseignées.  
- Fenêtre retenue : **2010–2015**.  

### 3. Complétude & pertinence
- Calcul des proportions de valeurs renseignées par année et indicateur.  
- Conservation d’une **quinzaine d’indicateurs** maximisant couverture et pertinence métier.  

### 4. Agrégation et matrice finale
- Construction d’une matrice **pays × indicateurs** via `pivot_table()`.  
- Agrégation des années par moyenne/médiane selon la distribution.  

### 5. Corrélations & réduction de redondance
- Calculs **Pearson** & **Spearman**.  
- Visualisation avec heatmaps.  
- Suppression des indicateurs fortement corrélés (|ρ| ≥ 0.7).  
- Conservation des plus pertinents pour l’expansion.  

### 6. Scoring & shortlist
- Normalisation des indicateurs.  
- Pondération métier :  
  - **60%** pour `IT.NET.USER.P2` (accès Internet, crucial pour une EdTech en ligne).  
  - **40%** pour `NY.GDP.PCAP.CD` (capacité économique).  
- Construction d’un **score composite de modernisation**.  
- Classement global des pays.  

---

## Résultats

### Indicateurs clés retenus
- `IT.NET.USER.P2` — Utilisateurs d’Internet pour 100 habitants.  
- `NY.GDP.PCAP.CD` — PIB par habitant (USD courants).  
- `SE.SEC.AGES` — Âge officiel d’entrée dans l’enseignement secondaire.  
- `SE.SEC.DURS` — Durée du cycle secondaire (années).  
- `SP.SEC.TOTL.IN` — Effectif total d’élèves inscrits au secondaire.  
- `indi_EcoNum` — Score composite de modernisation économique & numérique (créé).  

### Top pays par **score global**
- **Suisse, Norvège, Suède, Danemark, Islande, Allemagne, Finlande, États-Unis, Japon, Royaume-Uni, Luxembourg, Pays-Bas, Canada, Corée du Sud, France, Australie, Italie, Belgique, Pologne, République Tchèque**.  

### Valeurs sûres (intersection des deux approches)
Pays performants à la fois globalement et sur plusieurs indicateurs :  
- **Allemagne, Danemark, Finlande, Islande, Norvège, Italie, États-Unis**.  

---

## Support de présentation
Un résumé exécutif clair et visuel est fourni :  
 [`Expansion-Internationale-Strategie-Guidee-par-la-Data.pdf`](./Expansion-Internationale-Strategie-Guidee-par-la-Data.pdf)

---

## Installation & exécution

### Prérequis
- Python ≥ 3.10  
- [Poetry](https://python-poetry.org/) pour la gestion des dépendances  

### Installation
```bash
# 1. Créer l’environnement virtuel avec Poetry
poetry install

# 2. Activer l’environnement
poetry shell
````

### Reproduction

1. Placer les données brutes dans `projet_python_dataset/`.
2. Exécuter les notebooks dans l’ordre :

   * `Partie_1.ipynb` → Nettoyage des pays/tables → résultats dans `donnéesIssue1/`
   * `Partie_2.ipynb` → Sélection indicateurs/années → résultats dans `donnéesIssue2/`
   * `Partie_3.ipynb` → Analyses exploratoires, corrélations, scoring pays
3. Consulter les sorties intermédiaires (`donnéesIssue1/`, `donnéesIssue2/`) et le **classement final des pays**.
4. Présentation disponible dans `Expansion-Internationale-Strategie-Guidee-par-la-Data.pdf`.

---

## Bonnes pratiques appliquées

* Pas de *hardcoding* d’index (`iloc` évité).
* Comptages *avant/après* à chaque nettoyage.
* Documentation claire par **Markdown** dans les notebooks.
* Gestion rigoureuse des valeurs manquantes.
* Corrélations analysées sur données fiables uniquement.

---

## Licence & attribution

* **Code** : MIT
* **Données** : © [Banque mondiale — Education Statistics](https://datacatalog.worldbank.org/dataset/education-statistics)

---
