Prévision des ventes Rossmann Store Sales

Contexte

Prévoir les ventes quotidiennes des magasins Rossmann en utilisant des modèles de séries temporelles. L'objectif final est de produire des prévisions précises et compréhensibles, utilisables par le business pour la planification des stocks, la gestion des promotions et l’optimisation opérationnelle.

Les points clés :
- Prévision magasin par magasin, plutôt que sur l’ensemble des magasins.
- Évaluation via des métriques claires : MAE (erreur absolue moyenne) et RMSE (erreur quadratique moyenne).
- Visualisation des résultats via Power BI.

Structure du projet

Rossmann_Sales_Forecasting/
│
├── data/
│ ├── store.csv # Informations sur chaque magasin
│ ├── train.csv # Données de ventes historiques pour l'entraînement
│ ├── test.csv # Données pour tester la prédiction
│ └── sample_submission.csv # Exemple de format pour la soumission
│
├── notebooks/
│ ├── 01_data_preprocessing.ipynb # Préparation et nettoyage des données
│ ├── 02_exploration_data.ipynb # Analyse exploratoire des données
│ └── 03_modeling_prophet.ipynb # Modélisation et prévisions avec Prophet
│
├── models/
│ └── prophet_model.pkl # Modèle entraîné sauvegardé
│
├── outputs/
│ ├── sales_daily.csv # Ventes réelles journalières
│ └── forecast_daily.csv # Ventes prédites journalières avec intervalles de confiance
│
├── powerbi/
│ └── Rossmann_Forecast.pbix # Dashboard Power BI pour visualiser les résultats
│
├── requirements.txt # Packages Python nécessaires
└── README.md # Ce fichier

Technologies utilisées

- Python 3 : nettoyage et modélisation des données
- Prophet (Meta) : modèle de prévision de séries temporelles
- Pandas / Numpy : manipulation et transformation des données
- Matplotlib / Seaborn : visualisation graphique
- Power BI : visualisation interactive et interprétable par un public non-technique
- Git & GitHub : versionning du projet et partage

Instructions pour reproduire le projet

1. Installation des dépendances

```bash
pip install -r requirements.txt

2. Préparation des données

Copier les fichiers CSV dans le dossier data/.

Vérifier que les colonnes sont correctes (store, date, ventes, etc.).

3. Modélisation

Ouvrir 03_modeling_prophet.ipynb dans Jupyter ou VSCode.

Exécuter toutes les cellules :

Préparation des séries temporelles par magasin

Entraînement du modèle Prophet

Sauvegarde du modèle dans models/prophet_model.pkl

Génération des fichiers sales_daily.csv et forecast_daily.csv dans outputs/

4. Visualisation avec Power BI

Charger les fichiers sales_daily.csv et forecast_daily.csv.

Utiliser le slicer pour sélectionner un magasin.

Visualiser les ventes réelles et prédites avec intervalles d’incertitude.

Métriques d’évaluation

MAE (Mean Absolute Error) : erreur absolue moyenne, mesure la précision moyenne du modèle.

RMSE (Root Mean Squared Error) : erreur quadratique moyenne, pénalise davantage les grandes erreurs.
