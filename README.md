<p align="center">
  <img src="https://raw.githubusercontent.com/ousdem94-crypto/supply-chain-excel-analytics/main/images/supply_chain_excel_banner.png"
       alt="Supply Chain Analytics Banner"
       width="100%">
</p>

<h1 align="center">📊 Analyse de la chaîne d'approvisionnement avec Excel</h1>

<p align="center">
  Analyse commerciale • Inventaire • Prévisions • Fournisseurs • Promotions • Dashboard
</p>

<p align="center">

![Excel](https://img.shields.io/badge/Excel-Microsoft%20Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Preparation-5A2D82?style=for-the-badge)
![Data Analytics](https://img.shields.io/badge/Data%20Analytics-Supply%20Chain-orange?style=for-the-badge)
![GitHub](https://img.shields.io/badge/GitHub-Portfolio-black?style=for-the-badge&logo=github)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

</p>

---

# 📑 Sommaire

- [📌 Présentation du projet](#-présentation-du-projet)
- [🎯 Problématique métier](#-problématique-métier)
- [🗂️ Jeu de données](#️-jeu-de-données)
- [🛠️ Outils utilisés](#️-outils-utilisés)
- [🔎 Analyses exploratoires (EDA)](#-analyses-exploratoires-eda)
- [📊 Tableau de bord Excel](#-tableau-de-bord-excel)
- [📁 Fichiers du projet](#-fichiers-du-projet)
- [⚠️ Limites et apprentissages](#️-limites-et-apprentissages)
- [👨‍💻 Auteur](#-auteur)

---

## 📌 Présentation du projet

Ce projet est mon premier projet pratique d'analyse de données avec Microsoft Excel. L'objectif est d'explorer un jeu de données Supply Chain, de répondre à plusieurs questions métier et de présenter les principaux résultats dans un tableau de bord interactif.

Le projet est réalisé dans une démarche d'apprentissage progressif : les analyses et les visualisations sont documentées au fur et à mesure, sans chercher à produire un résultat artificiellement parfait.

## 🎯 Problématique métier

**Comment exploiter les données de la chaîne d'approvisionnement pour comprendre la performance commerciale, suivre les stocks, évaluer les prévisions, comparer les fournisseurs et les entrepôts, et repérer certains risques opérationnels ?**

## 🗂️ Jeu de données

- **91 250 observations** couvrant l'année 2024.
- 50 SKU, 5 entrepôts, 10 fournisseurs et 4 régions.
- Données portant notamment sur les ventes, les stocks, les délais fournisseurs, les points de commande, les prévisions et les promotions.

## 🛠️ Outils utilisés

- **Microsoft Excel** : formules, filtres avancés, tableaux croisés dynamiques, graphiques, segments et tableaux de bord.
- **Power Query** : importation, préparation et contrôles de données.
- **GitHub** : documentation et suivi des versions.

## 🔎 Analyses exploratoires (EDA)

Sept axes métier ont été réalisés dans le classeur d'analyse :

| Analyse | Question / objectif |
|---|---|
| **EDA-01 — Performance commerciale des SKU** | Quels SKU contribuent le plus au chiffre d'affaires et comment se répartit la contribution du portefeuille ? |
| **EDA-02 — Inventaire** | Quelle est la répartition des observations selon le statut de risque de stock, notamment par entrepôt ? |
| **EDA-03 — Demande et prévisions** | Quels SKU présentent les écarts moyens les plus élevés entre les ventes et les prévisions ? |
| **EDA-04 — Fournisseurs** | Comment se comparent les délais moyens et les écarts de délai entre fournisseurs ? |
| **EDA-05 — Entrepôts et régions** | Comment les unités vendues se répartissent-elles entre les entrepôts et les régions ? |
| **EDA-06 — Risque Supply Chain** | Quels enregistrements présentent un risque de stock au regard du niveau de stock et du point de commande ? |
| **EDA-07 — Analyse des promotions** | Comment les ventes, le chiffre d'affaires et la marge brute moyens diffèrent-ils selon la présence d'une promotion ? |

### Quelques résultats documentés

- **EDA-01 :** SKU_38, SKU_40 et SKU_11 figurent parmi les principales références en chiffre d'affaires. Il faut cumuler 38 SKU sur 50 pour atteindre environ 80 % du chiffre d'affaires.
- **EDA-02 / EDA-06 :** le classeur recense 4 787 observations classées « Risque » sur 91 250, soit environ 5,25 % selon l'indicateur calculé.
- **EDA-04 :** les délais moyens sont comparés pour les 10 fournisseurs.
- **EDA-05 :** les volumes vendus sont comparés entre 5 entrepôts et 4 régions.
- **EDA-07 :** les moyennes par observation sont plus élevées dans les enregistrements avec promotion : environ 24,9 unités contre 19,5 ; 456,85 de CA contre 356,08 ; et 151,68 de marge brute contre 118,10.

**Précaution d'interprétation :** les écarts observés entre les périodes avec et sans promotion indiquent une association, pas une preuve que la promotion est à elle seule la cause des différences.

## 📊 Tableau de bord Excel

Le tableau de bord est conservé dans un classeur séparé afin d'alléger le classeur d'analyse et de limiter les ralentissements sur l'ordinateur utilisé pour ce projet.

Il contient :
- quatre KPI principaux : chiffre d'affaires, unités vendues, marge brute et stock total ;
- des segments pour l'entrepôt, la région et le SKU ;
- le chiffre d'affaires par entrepôt et par région ;
- l'évolution mensuelle des unités vendues et des prévisions ;
- le Top 5 des produits vendus ;
- le Top 3 des fournisseurs ;
- une section présentant les variations moyennes associées aux promotions.

### Aperçu du tableau de bord

<p align="center">
  <img src="./images/dashboard_overview.PNG" alt="Vue générale du dashboard Excel" width="90%">
</p>

<p align="center">
  <img src="./images/dashboard_promotions.PNG" alt="Impact des promotions" width="90%">
</p>

## 📁 Fichiers du projet

- **Classeur d'analyse :** [Supply_Chain_EXCEL_v04.xlsx](./Supply_Chain_EXCEL_v04.xlsx)
- **Classeur du tableau de bord :** [Supply_Chain_EXCEL_Dashboard.xlsx](./Supply_Chain_EXCEL_Dashboard.xlsx)

### Note sur les liaisons externes du dashboard

Les trois KPI de l'impact des promotions récupèrent leurs valeurs depuis le classeur d'analyse v04 au moyen de liaisons externes Excel. Après téléchargement des deux fichiers sur un autre ordinateur, Excel peut demander de rétablir ou de mettre à jour ces liaisons.

## ⚠️ Limites et apprentissages

- Le tableau de bord représente une première réalisation avec Excel ; il sera amélioré au fil des projets.
- Les KPI de promotions dépendent d'une liaison entre les deux classeurs.
- Les comparaisons avec et sans promotion sont descriptives et ne constituent pas une analyse causale.
- La priorité a été donnée à la compréhension des indicateurs, à la cohérence des calculs et à la réalisation pratique plutôt qu'à une mise en forme parfaite.

## 👨‍💻 Auteur

**Ousmane DEMBELE**  
Data Analyst | SQL | Excel | Power BI | Data Analytics appliquée à l'Agriculture et à l'Agroalimentaire

- [GitHub](https://github.com/ousdem94-crypto)
- [Projet SQL associé](https://github.com/ousdem94-crypto/sql-supply-chain-analytics)

---

⭐ Si ce projet vous a intéressé, n'hésitez pas à lui attribuer une étoile sur GitHub.

