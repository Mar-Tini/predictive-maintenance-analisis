# Predictive Maintenance - Prédiction du Type de Panne

## Description
Projet visant à prédire le **type de panne (`Failure Type`)** des machines industrielles à partir de données de maintenance prédictive.

---

## Objectif
- Détecter automatiquement les pannes potentielles.  
- Comparer les **valeurs réelles** avec les **prédictions du modèle** pour évaluer sa performance.  

---

## Méthode
1. Prétraitement des données et encodage des colonnes catégorielles.  
2. Séparation des données en ensembles **train** et **test**.  
3. Entraînement d'un modèle `RandomForestClassifier`.  
4. Visualisation des résultats via un graphique côte à côte pour **données réelles vs prédictions**.  

---

## Résultat
- Le modèle prédit correctement la majorité des pannes avec un **score de précision de 98,15%** sur les données de test.  
- Sur les données d’entraînement, le score est de **100%**, montrant que le modèle a parfaitement appris le jeu d’entraînement.  
- La légère différence entre train et test indique un **petit surapprentissage**, mais le modèle **généralise très bien**.  
- Les graphiques permettent de visualiser facilement la correspondance entre **valeurs réelles** et **prédictions**.

---


