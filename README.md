#  Projet d'Analyse de Données Multi-Logit

Ce dépôt rassemble les travaux pratiques et d'études de cas réalisés dans le cadre du cours d'**Analyse de Données** (Semestre VI) de la Licence Mathématiques-Informatique à l'**UCAO-UUT**. 

L'objectif de ce projet est d'explorer, de modéliser et de classifier des structures de données complexes en appliquant des méthodes statistiques multidimensionnelles à travers différents logiciels métiers.

## 👤 Auteur & Encadrement
* **Réalisé par** : Living Emmanuel Koffi ASSOGBA
* **Chargé de cours** : Mme OGOUMEDI Obidon
* **Période** : Mai 2025

---

## Structure et Méthodologie du Projet

Le projet est divisé en deux grandes parties complémentaires basées sur des cas réels :

###  Partie 1 : Étude Préliminaire — Base « Eaux »
Analyse exploratoire et descriptive menée pour caractériser la composition physico-chimique de différentes eaux de source et minérales.
* **Traitements** : Tri à plat, analyse de la distribution (moyenne, écart-type, étendue) des composants clés (Calcium, Magnésium, Chlorure).
* **Test d'hypothèse** : Vérification statistique des affirmations de teneur nutritionnelle entre types d'eaux.
* **Outil** : IBM SPSS Statistics v25.

### Partie 2 : Analyse Factorielle & Clustering — Base « Aliments »
Mise en œuvre d'une chaîne de traitement statistique complète pour réduire la dimensionnalité des données nutritionnelles et regrouper les profils d'aliments similaires.
1. **Analyse en Composantes Principales (ACP)** : 
   * Étude des corrélations entre variables continues (KCal, Protéines, Lipides, Glucides).
   * Sélection des facteurs significatifs (valeurs propres), analyse des contributions ($cos^2$) et projection sur les plans factoriels.
2. **Classification Ascendante Hiérarchique (CAH)** :
   * Calcul des matrices de distances euclidiennes.
   * Agrégation selon la méthode de Ward ($Ward.D2$) et construction du dendrogramme pour identifier le nombre optimal de classes.
   * Interprétation et caractérisation des profils des clusters obtenus.
* **Outils** : RStudio (Packages `FactoMineR`, `factoextra`, `dendextend`) & SPAD v5.5.

---

##  Compétences Statistiques Valorisées
* **Statistiques Descriptives & Inférentielles** : Traitement de données massives, gestion des valeurs manquantes, croisements de variables.
* **Analyse de Données Multidimensionnelles** : Maîtrise théorique et pratique de l'ACP et des algorithmes de clustering (CAH).
* **Compétences Logiciels** : Flexibilité sur trois environnements distincts (R, SPSS, SPAD).

---

## 📁 Organisation des Fichiers dans le Dépôt

Pour faciliter la lecture, les fichiers de données, scripts et rapports sont structurés ainsi :

* `Rapport_Analyse_Donnees.pdf` : Le livrable final complet avec l'ensemble des interprétations et annexes graphiques.
* `/SPSS` : Base de données (`.sav`), syntaxe des commandes (`.sps`) et fichier de résultats (`.spv`) pour la base Eaux.
* `/RStudio` : Script RMarkdown (`.Rmd`) contenant tout le code d'automatisation de l'ACP et de la CAH.
* `/SPAD` : Fichiers sources de l'environnement SPAD (`.sba`, `.DAR`, `.LAR`).
