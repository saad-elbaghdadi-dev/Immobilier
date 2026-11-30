# 🏠 Analyse des prix de l'immobilier en Californie

## 📌 Présentation du projet

Ce projet a été réalisé dans le cadre d'un mini-projet d'analyse de données par le **Groupe 8 – Immobilier**.

L'objectif est d'étudier les prix des logements en Californie et de comprendre les facteurs qui expliquent leurs variations d'un quartier à un autre.

Pour cette analyse, nous avons utilisé le dataset **California Housing Prices**, disponible sur Kaggle et basé sur le recensement américain de 1990.

## 🎯 Objectifs

- Explorer et comprendre les données immobilières.
- Nettoyer et préparer le dataset.
- Étudier les relations entre les différentes variables.
- Analyser l'influence du revenu et de la localisation sur les prix.
- Identifier les quartiers offrant un meilleur rapport qualité-prix.

## 🛠️ Technologies utilisées

- **Python** : analyse et traitement des données.
- **Pandas** : manipulation et nettoyage des données.
- **Matplotlib** : visualisation graphique.
- **Jupyter Notebook** : environnement de développement.

## 🔄 Méthodologie

Le projet a été réalisé en plusieurs étapes :

1. Exploration du dataset et compréhension de ses variables.
2. Nettoyage des données et traitement des valeurs manquantes.
3. Analyse des corrélations entre les caractéristiques des quartiers et les prix.
4. Visualisation des résultats à travers différents graphiques.
5. Interprétation des résultats et formulation de recommandations.

## 📊 Principaux résultats

Notre analyse a permis de dégager plusieurs observations intéressantes :

- Le revenu médian est la variable la plus fortement corrélée au prix des logements, avec un coefficient de **+0,64**.
- Les quartiers proches de la côte présentent généralement des prix plus élevés que ceux situés à l'intérieur des terres.
- Après le nettoyage, le dataset contient **19 568 observations**.
- Nous avons identifié **1 995 quartiers** offrant un rapport qualité-prix intéressant, avec un prix médian d'environ **142 900 $**, soit près de 18 % de moins que la médiane générale.

## 💡 Recommandations

À partir des résultats obtenus, nous recommandons de ne pas se baser uniquement sur le prix d'un logement, mais également de prendre en compte le revenu médian du quartier, la taille des logements et leur localisation.

Les quartiers situés à l'intérieur des terres peuvent notamment représenter une alternative intéressante pour les acheteurs recherchant des prix plus accessibles.

## 📁 Structure du projet

```text
Immobilier/
│
├── .gitignore
├── LICENSE
├── README.md
├── housing.csv
├── projet_groupe8.ipynb
└── requirements.txt
```

## 🚀 Installation et exécution

**1. Cloner le dépôt**

```bash
git clone https://github.com/saad-elbaghdadi-dev/Immobilier.git
```

**2. Accéder au projet**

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

Ouvrir ensuite `projet_groupe8.ipynb` pour consulter et exécuter l'analyse.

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

*Projet académique réalisé dans le cadre de notre formation en Informatique Décisionnelle et Intelligence Artificielle.*