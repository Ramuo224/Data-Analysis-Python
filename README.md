# 🐍 Data Analysis & Visualisation en Python

**Collection de notebooks Jupyter dédiés au calcul scientifique vectorisé, à l'analyse exploratoire de données (EDA) et à la visualisation décisionnelle avec Python.**

---

## 🔢 1. Calcul Numérique & Vectorisation (`NumPy/`)

**Objectif :** Maîtriser la manipulation de tableaux multidimensionnels (*ndarrays*), l'algèbre linéaire et l'optimisation des calculs sans boucles Python.

* **Contenu :** 2 notebooks pratiques exécutés (`NumPy/`).
* **Compétences clés :** Création et remodelage de matrices (`reshape`, `axis`), indexation et masques booléens (`np.isnan`), broadcasting, statistiques descriptives (`mean`, `std`, `percentile`) et simulation numérique.

---

## 🚢 2. Analyse Exploratoire du Titanic (`Pandas_Titanic/`)

**Objectif :** Nettoyer, croiser et visualiser les données historiques des passagers du Titanic pour identifier les facteurs déterminants de survie.

* **Étapes de l'analyse (EDA) :**
  * **Nettoyage & Préparation :** Traitement des valeurs manquantes (`Age`, `Cabin`, `Embarked`), typage et création de variables (*Feature Engineering*).
  * **Analyses croisées :** Calcul des taux de survie par classe (`Pclass`), sexe (`Sex`), âge et port d'embarquement via `groupby` et tableaux croisés (`pivot_table`).
  * **Visualisation :** Graphiques comparatifs réalisés avec **Matplotlib** et **Seaborn**.

---

## 📈 3. Analyse Commerciale & Interprétation des Ventes (`Pandas_Analyse_Ventes/`)

**Objectif :** Exploiter un jeu de données commerciales avec Pandas et Matplotlib afin d'analyser les performances de vente et formuler des recommandations métier.

* **Étapes & Livrables :**
  * **Préparation & Agrégation (Pandas) :** Nettoyage des données, calculs de chiffre d'affaires, regroupements par catégories, périodes et modes de paiement (`groupby`, `pivot_table`).
  * **Data Visualisation (Matplotlib) :** Création de graphiques clairs et personnalisés (courbes d'évolution, histogrammes comparatifs, boîtes à moustaches / *boxplots* de distribution des montants).
  * **Interprétation Business :** Analyse rédigée des tendances clés, identification des segments les plus rentables et pistes d'optimisation commerciale.

---

## 🛠️ Stack Technique

* **Langage & Environnement :** Python 3, Jupyter Notebook / Google Colab
* **Manipulation & Calcul :** NumPy, Pandas
* **Data Visualisation :** Matplotlib, Seaborn

---

© 2026 Oumar Keïta ([Ramuo224](https://github.com)) — Tous droits réservés.
