# 🏠 Analyse des prix de l'immobilier en Californie

## 📌 Présentation du projet

Ce projet consiste à analyser les prix des logements en Californie afin de mieux comprendre les facteurs qui influencent leurs variations d'un quartier à un autre.

À partir du dataset **California Housing Prices**, disponible sur Kaggle, nous étudions les relations entre les prix immobiliers, le revenu médian des habitants, les caractéristiques des logements et leur localisation géographique.

## 🎯 Objectifs

- Explorer et comprendre les données immobilières.
- Nettoyer et préparer le dataset.
- Identifier les facteurs liés aux prix des logements.
- Étudier l'influence du revenu et de la localisation.
- Visualiser les tendances et les relations entre les variables.
- Identifier les quartiers offrant un meilleur rapport qualité-prix.

## 🛠️ Technologies utilisées

- **Python** : analyse et traitement des données.
- **Pandas** : manipulation et nettoyage des données.
- **Matplotlib** : visualisation des données.
- **Jupyter Notebook** : environnement de développement.

## 🔄 Méthodologie

Le projet a été réalisé en plusieurs étapes :

1. Exploration et compréhension du dataset.
2. Nettoyage et préparation des données.
3. Analyse exploratoire des données (EDA).
4. Étude des corrélations et visualisation graphique.
5. Interprétation des résultats et formulation de recommandations.

## 📊 Principaux résultats

L'analyse a permis de mettre en évidence plusieurs observations :

- Le revenu médian est la variable la plus fortement corrélée au prix des logements, avec un coefficient de **+0,64**.
- Les quartiers côtiers présentent généralement des prix plus élevés que ceux situés à l'intérieur des terres.
- Après nettoyage, le dataset contient **19 568 observations**.
- **1 995 quartiers** ont été identifiés comme présentant un bon rapport qualité-prix.
- Le prix médian de ces quartiers est d'environ **142 900 $**, soit près de 18 % de moins que la médiane générale.

## 💡 Recommandations

Les résultats montrent qu'il est important de prendre en compte plusieurs critères lors de l'évaluation d'un logement : le prix, le revenu médian du quartier, la taille des logements et la localisation.

Les quartiers situés à l'intérieur des terres peuvent notamment représenter une alternative intéressante pour les acheteurs recherchant des prix plus accessibles.

## 📁 Structure du projet

```text
Immobilier/
│
├── .gitignore
├── LICENSE
├── README.md
├── housing.csv
├── Analyse_Immobilier.ipynb
└── requirements.txt
```

## 🚀 Installation et exécution

**1. Cloner le dépôt**

```bash
git clone https://github.com/saad-elbaghdadi-dev/Immobilier.git
```

**2. Accéder au dossier**

```bash
cd Immobilier
```

**3. Installer les dépendances**

```bash
pip install -r requirements.txt
```

**4. Lancer Jupyter Notebook**

```bash
jupyter notebook
```

Ouvrir ensuite `Analyse_Immobilier.ipynb` pour consulter et exécuter l'analyse.

## 👨‍💻 Auteurs

- **Saad El Baghdadi**
- **Mohammed Amine El Basri**

---

*Projet indépendant d'analyse de données consacré à l'étude du marché immobilier en Californie.*