# 🏠 Analyse des prix de l'immobilier en Californie

## 📌 Présentation du projet

Ce projet a été réalisé dans le cadre d'un travail pratique en analyse de données, par le **Groupe 8 – Immobilier**, au sein de la filière Informatique Décisionnelle et Intelligence Artificielle (IDIA).

L'idée de départ est assez simple : pourquoi deux logements situés dans des quartiers différents peuvent-ils avoir des prix aussi éloignés, même lorsqu'ils présentent certaines caractéristiques similaires ?

Pour répondre à cette question, nous avons adopté le rôle de data analysts travaillant pour une agence immobilière en Californie. Notre mission consiste à explorer les données disponibles, identifier les facteurs qui influencent les prix des logements et proposer quelques recommandations utiles aux acheteurs.

Pour mener cette étude, nous avons utilisé le dataset **California Housing Prices**, disponible sur Kaggle et issu du recensement américain de 1990.

## 🎯 Objectifs du projet

Les principaux objectifs de cette étude sont :

- Comprendre les caractéristiques du marché immobilier californien à travers les données disponibles.
- Identifier les variables les plus liées au prix médian des logements.
- Étudier l'influence du revenu des habitants sur les prix immobiliers.
- Observer les différences de prix selon la localisation géographique des quartiers.
- Détecter et traiter les valeurs manquantes et les données incohérentes.
- Identifier les quartiers offrant un meilleur rapport qualité-prix.
- Présenter les résultats sous forme de graphiques et de recommandations.

## 🛠️ Technologies et outils utilisés

Nous avons principalement utilisé Python et ses bibliothèques pour réaliser les différentes étapes de l'analyse.

| Outil / Bibliothèque | Utilisation |
|---|---|
| Python | Langage de programmation principal |
| Pandas | Manipulation, exploration et nettoyage des données |
| Matplotlib | Création des graphiques et visualisation |
| Jupyter Notebook | Développement et exécution de l'analyse |
| Kaggle | Source du jeu de données |

## 📂 Présentation du dataset

Le jeu de données utilisé est **California Housing Prices**.

Il contient initialement **20 640 observations**, chacune représentant un quartier en Californie.

Les données regroupent plusieurs informations, notamment :

- La localisation géographique (latitude et longitude).
- Le revenu médian des habitants.
- L'âge médian des logements.
- Le nombre de pièces et les caractéristiques des logements.
- La population et le nombre de ménages.
- Le prix médian des logements.

Ces différentes variables permettent d'étudier les relations entre les caractéristiques des quartiers et les prix immobiliers.

## 🔄 Méthodologie et étapes de réalisation

L'analyse a été réalisée progressivement, en suivant les principales étapes d'un projet de Data Analysis.

### 1. Exploration des données

Dans un premier temps, nous avons examiné la structure du dataset afin de comprendre les différentes colonnes, leurs types et les informations qu'elles contiennent.

Cette étape nous a permis d'avoir une première vision des données et de repérer les éventuels problèmes avant de commencer l'analyse.

### 2. Nettoyage et préparation des données

Avant de tirer des conclusions, nous avons procédé à plusieurs opérations de nettoyage :

- Identification des valeurs manquantes.
- Remplacement des 207 valeurs manquantes dans la colonne des chambres par la médiane.
- Vérification et absence de doublons.
- Suppression des 965 observations présentant un prix médian plafonné à 500 001 $.
- Élimination des observations présentant des valeurs incohérentes, notamment les quartiers ayant 15 pièces par ménage ou plus.

Après ces opérations, le dataset contient **19 568 observations**, soit environ 5,2 % de lignes supprimées.

### 3. Analyse exploratoire des données

Une fois les données préparées, nous avons étudié les relations entre les différentes variables et le prix médian des logements.

Nous avons notamment analysé :

- La corrélation entre le revenu médian et le prix des logements.
- Les différences de prix entre les groupes de revenus.
- L'influence de la localisation géographique.
- Les écarts de prix entre les quartiers côtiers et ceux situés à l'intérieur des terres.

### 4. Visualisation des résultats

Pour rendre les résultats plus faciles à comprendre, nous avons réalisé plusieurs représentations graphiques :

- **Graphique de corrélation :** pour comparer les relations entre les variables et le prix médian.
- **Diagramme en barres :** pour observer l'évolution des prix selon les groupes de revenus.
- **Carte géographique :** pour visualiser la répartition des prix des logements en Californie.

Ces visualisations facilitent l'interprétation des données et permettent de mieux identifier les tendances du marché immobilier.

## 📊 Principaux résultats et découvertes

L'analyse nous a permis de dégager plusieurs résultats intéressants.

### 1. Le revenu médian : un facteur important

Le revenu médian est la variable qui présente la plus forte corrélation avec le prix des logements, avec un coefficient de **+0,64**.

En divisant les quartiers en quatre groupes selon leur revenu, nous avons constaté que le prix médian passe de **102 550 $** pour le groupe à faible revenu à **269 100 $** pour le groupe à revenu élevé.

Cela montre une relation importante entre le niveau de revenu d'un quartier et le prix de ses logements.

### 2. L'influence de la localisation géographique

La localisation joue également un rôle important.

Notre analyse géographique montre que les quartiers situés près de la côte, notamment autour de la baie de San Francisco et de Los Angeles, présentent généralement des prix plus élevés.

| Localisation | Prix médian |
|---|---:|
| Intérieur des terres | 107 800 $ |
| Zones côtières | 207 600 à 219 850 $ |

Les prix à l'intérieur des terres sont donc nettement inférieurs à ceux des zones côtières.

### 3. Identification des quartiers offrant un bon rapport qualité-prix

Nous avons également cherché à identifier les quartiers qui présentent un bon équilibre entre le revenu des habitants, la taille des logements et leur prix.

Pour cela, nous avons retenu les quartiers qui respectent trois conditions :

- Un revenu médian supérieur à la médiane générale (3,45).
- Un nombre de pièces par ménage supérieur à la médiane (5,18).
- Un rapport prix/revenu parmi les 25 % les plus faibles (inférieur à 3,82).

Cette sélection nous a permis d'identifier **1 995 quartiers** présentant un rapport qualité-prix intéressant.

| Indicateur | Ensemble des quartiers | Quartiers sélectionnés |
|---|---:|---:|
| Prix médian | 173 900 $ | 142 900 $ |
| Revenu médian | 3,45 | 4,56 |
| Pièces par ménage | 5,18 | 6,07 |
| Rapport prix/revenu | 4,9 | 3,2 |

Les quartiers sélectionnés présentent ainsi un prix médian inférieur d'environ **18 %**, tout en ayant un revenu médian et un nombre de pièces par ménage plus élevés.

## 💡 Recommandations

À partir des résultats obtenus, nous proposons quelques recommandations à une personne souhaitant acheter un logement en Californie :

1. Ne pas se baser uniquement sur le prix du logement, mais prendre également en compte le revenu médian du quartier et la taille des logements.
2. Considérer les quartiers situés à l'intérieur des terres, qui peuvent offrir des prix plus accessibles.
3. Comparer le rapport prix/revenu avant de prendre une décision d'achat.
4. Pour les personnes qui préfèrent vivre près de la côte, privilégier les quartiers présentant un meilleur équilibre entre le prix et les caractéristiques du logement.

## 📁 Structure du projet

```text
Immobilier/
│
├── housing.csv              # Jeu de données utilisé
├── projet_groupe8.ipynb     # Notebook contenant l'analyse
├── README.md                # Documentation du projet
├── LICENSE                  # Licence du projet
└── .gitignore               # Fichiers ignorés par Git
```

## 🚀 Installation et exécution

Pour reproduire cette analyse sur votre machine, suivez les étapes suivantes.

**1. Cloner le dépôt GitHub**

```bash
git clone URL_DU_DEPOT
```

**2. Accéder au dossier du projet**

```bash
cd Immobilier
```

**3. Installer les bibliothèques nécessaires**

```bash
pip install pandas matplotlib jupyter
```

**4. Lancer Jupyter Notebook**

```bash
jupyter notebook
```

**5. Exécuter le notebook**

Ouvrir le fichier `projet_groupe8.ipynb`, puis exécuter les cellules dans l'ordre pour découvrir les différentes étapes de l'analyse.

## 👥 Membres du groupe

**Groupe 8 – Immobilier**

- El Basri Mohammed Amine
- EL BAGHDADI Saad

**Département :** Génie Informatique  
**Filière :** Informatique Décisionnelle et Intelligence Artificielle (IDIA)  
**Établissement :** École Supérieure de Technologie – Oujda  
**Université :** Université Mohammed Premier  
**Année universitaire :** 2025–2026

---

## 📝 Conclusion

Ce travail nous a permis de mettre en pratique les différentes étapes d'un projet d'analyse de données : exploration, nettoyage, préparation, visualisation et interprétation.

Au-delà des graphiques et des chiffres, cette étude nous a surtout montré l'importance de bien comprendre les données avant de prendre des décisions.

Nous avons notamment constaté que le revenu médian et la localisation géographique sont deux éléments particulièrement importants pour comprendre les différences de prix entre les quartiers californiens.

*Projet académique réalisé dans le cadre de notre formation en Informatique Décisionnelle et Intelligence Artificielle.*