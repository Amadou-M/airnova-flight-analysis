# Analyse Prédictive des Vols - AirNova

## Description
Projet Data Science pour le Master 1 : Analyse de 300 vols d'AirNova pour prédire les retards. Inclut chargement de données (CSV/JSON), prétraitement, statistiques descriptives, visualisations, modélisation ML (Arbre de Décision, Random Forest, Régression Logistique), et recommandations opérationnelles.

**Objectif** : Aider AirNova à optimiser ses opérations en identifiant les facteurs de retards.

## Structure du Projet
- **Partie 1** : Chargement et prétraitement (ingestion, audit, feature engineering).
- **Partie 2** : Statistiques descriptives (univariées, bivariées).
- **Partie 3** : Visualisations (distributions, heatmaps, etc.).
- **Partie 4** : Machine Learning (préparation, modèles, évaluation, amélioration).
- **Partie 5** : Synthèse et recommandations.

## Fichiers
- `airnova_analysis.ipynb` : Notebook Jupyter principal (exécutez avec Jupyter Notebook ou Lab).
- `airnova_flights.csv` / `airnova_flights.json` : Données sources.
- `enonce_airnova_Datasciences.docx.pdf` : Énoncé du projet.
- `requirements.txt` : Dépendances (installez avec `pip install -r requirements.txt`).

## Installation et Exécution
1. Clonez le repo : `git clone https://github.com/tonusername/airnova-flight-analysis.git`
2. Installez les dépendances : `pip install -r requirements.txt`
3. Ouvrez le notebook : `jupyter notebook airnova_analysis.ipynb`
4. Exécutez Kernel > Restart & Run All pour vérifier la reproductibilité.

## Résultats Clés
- Modèle recommandé : Random Forest (meilleur F1-score ~X%).
- Recommandations : Optimiser les vols en été, surveiller les appareils spécifiques, etc.

## Limites
- Dataset limité à 300 vols.
- Pas de données externes (météo réelle).

Contact : [Ton email ou LinkedIn]

License : MIT