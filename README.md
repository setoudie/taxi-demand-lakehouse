# Taxi Demand Lakehouse : prévoir la demande de taxis à New York
 
Projet fil rouge de ma formation en data engineering et IA (projet 1 sur 4 : transport).
 
## Objectif
 
Prévoir la demande de taxis par zone et par heure à New York, pour aider à positionner les chauffeurs là où la demande sera la plus forte.
 
Objectifs de formation :
- Obtenir la certification **Databricks Certified Data Engineer Associate** (examen en anglais).
- Préparer ensuite la certification **Microsoft DP-750**.
 
## Données
 
| Source | Contenu | Format |
|---|---|---|
| NYC TLC Trip Records | Courses de taxis, un fichier par mois | Parquet |
| Taxi Zone Lookup | Référentiel des zones de taxi | CSV |
| Météo horaire | Température, précipitations, vent | JSON imbriqué |
| Jours fériés | Calendrier des jours fériés | CSV ou JSON |
 
## Environnement
 
- Databricks Free Edition (calcul serverless).
- Fichiers téléversés dans un volume Unity Catalog.
- Dossier Git Databricks relié à ce dépôt GitHub.
 
## Architecture médaillon
 
| Couche | Rôle | Exemple de table |
|---|---|---|
| Bronze | Données brutes ingérées telles quelles (Auto Loader, COPY INTO) | `bronze_trips`, `bronze_weather` |
| Silver | Données nettoyées, typées, dédupliquées, jointes | `silver_trips`, `silver_weather` |
| Gold | Tables métier prêtes pour la BI et le ML | `gold_demand_by_zone_hour` |
 
Espace de noms Unity Catalog : `catalog.schema.table`.
 
## Livrables
 
1. Lakehouse médaillon bronze / silver / gold dans Unity Catalog.
2. Pipeline déclaratif Lakeflow Spark Declarative Pipelines avec expectations.
3. Lakeflow Job déclenché à l'arrivée de fichier.
4. Gouvernance : droits, filtres de lignes, masques de colonnes.
5. CI/CD avec bundles Databricks et GitHub Actions.
6. Modèle de prévision suivi avec MLflow, et scoring batch.
7. Tableau de bord AI/BI.
 
## Plan sur 12 semaines (démarrage le 23 novembre 2026)
 
Séance quotidienne de 14h à 17h (heure de Dakar), du lundi au samedi.
 
| Semaine | Thème | Domaine d'examen |
|---|---|---|
| 1 | Concepts, mise en place, exploration des données, SQL avancé | Plateforme |
| 2 | Ingestion bronze : Auto Loader, COPY INTO, JSON météo | Ingestion |
| 3 | Nettoyage silver : types, nulls, déduplication, jointures, MERGE | Transformation |
| 4 | Modélisation gold : schéma en étoile, SCD2, vues matérialisées, premier tableau de bord | Transformation |
| 5 | Pipeline déclaratif Lakeflow, expectations | Pipelines |
| 6 | Orchestration : Lakeflow Jobs | Orchestration |
| 7 | Gouvernance et sécurité | Gouvernance |
| 8 | CI/CD et optimisation | Déploiement |
| 9 | Machine learning 1 : features, modèle de référence, XGBoost ou LightGBM, MLflow | ML |
| 10 | Machine learning 2 et finalisation : modèle dans Unity Catalog, scoring batch, README, démo | ML |
| 11 | Préparation à l'examen | Révision |
| 12 | Tests blancs chronométrés et réservation de l'examen | Révision |
 
Structure d'une séance (lundi au vendredi) :
- 14h-15h : apprentissage ciblé.
- 15h-16h : construction sur le projet.
- 16h-17h : questions type examen, notes des erreurs, commit Git, journal de bord.
 
Le samedi : lecture de fond, revue de la semaine avec mini-démo, 15 à 20 questions de révision.
 
## Structure du dépôt
 
```
taxi-demand-lakehouse/
  README.md
  00_setup                  notebook de mise en place (catalogue, schémas, volumes)
  notes/                    notes de cours et erreurs par semaine
  notebooks/                notebooks d'exploration et de transformation
  pipelines/                code du pipeline Lakeflow
  jobs/                     définitions des jobs
  tests/                    tests
```
 
À adapter au fil des semaines.
 
## Conventions
 
- Noms de tables en minuscules avec underscores : `bronze_trips`, `silver_trips`, `gold_demand_by_zone_hour`.
- Un commit par séance, message de la forme `S1J1: sujet, score`.
- Aucun secret ni jeton dans le dépôt.
 
## Suivi de progression
 
- [ ] Semaine 1 : concepts et mise en place
- [ ] Semaine 2 : ingestion bronze
- [ ] Semaine 3 : nettoyage silver
- [ ] Semaine 4 : modélisation gold
- [ ] Semaine 5 : pipeline déclaratif
- [ ] Semaine 6 : orchestration
- [ ] Semaine 7 : gouvernance
- [ ] Semaine 8 : CI/CD et optimisation
- [ ] Semaine 9 : machine learning 1
- [ ] Semaine 10 : machine learning 2 et finalisation
- [ ] Semaine 11 : préparation à l'examen
- [ ] Semaine 12 : tests blancs et réservation de l'examen
 
## Prochains projets
 
2. Énergie (orienté data science)
3. Temps réel et MLOps
4. IA moderne
 