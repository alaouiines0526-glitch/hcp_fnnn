# ENE Insights V5 — plateforme décisionnelle du marché du travail 

plateforme : ETL Python (dépivotage), entrepôt PostgreSQL 15 en constellation
(11 dimensions, 10 faits, journal d'audit) et application Streamlit multipage.

## 

| Application**8515** 
| PostgreSQL (hôte)**5445** 
| Conteneurs **emo_v5_db, emo_v5_etl, emo_v5_app** 
| Réseau **emo_v5_net** 
| Volume **emo_v5_pgdata** 
| Base / utilisateur **emo_db_v5 / emo_user_v5** 
| Mot de passe**dans `.env`** 

## Démarrage

```bash
docker compose up --build
```

Application : http://localhost:8515  —  PostgreSQL : `localhost:5445` (base `emo_db_v5`, utilisateur `emo_user_v5`,
mot de passe dans `.env`).

Ordre de démarrage : `db` (attend le healthcheck) → `etl` (service ponctuel, s'arrête à la fin) → `app`.
Si l'ETL échoue (contrôle bloquant), l'application ne démarre pas : consultez `docker compose logs etl`.


## Structure

```
db/schema.sql            schéma décisionnel (dimensions, faits, contraintes CHECK, etl_audit)
etl/transform.py         lecture Excel, propagation des cellules fusionnées, dépivotage, normalisation, contrôles
etl/load.py              chargement transactionnel, vérification des volumes, journal d'audit
app/app.py               routeur multipage
app/common.py            accès aux données, graphiques, onglets réutilisables
app/pages/               accueil, chômage, activité, emploi, explorateur, méthodologie
documents/stage/emo/     les 10 classeurs Excel sources (ENE)
tests/test_transform.py  test du dépivotage sur les classeurs réels
```

## Choix de conception

- **Dépivotage** : les cellules fusionnées sont propagées avant le `melt` ; les libellés sont normalisés
  (Total / National / Ensemble → « Ensemble », « Feminin » → « Féminin »).
- **Aucun remplissage** : une cellule vide dans la source donne une ligne absente, jamais un zéro ni un membre fictif.
- **Contrôles** : doublons sur la clé (bloquant), valeurs hors 0-100 (rejetées et comptées), volumes attendus et somme
  des répartitions (avertissements), comptage final en base égal au nombre de lignes chargeables.
- **Audit** : table `etl_audit` (lues = chargées + rejetées), affichée dans la page Méthodologie.
- **Graphiques** : jamais de taux empilés ; courbes pour l'évolution, barres groupées pour comparer, barres triées
  pour classer les provinces, parts à 100 % pour les répartitions (sur un seul trimestre ou une seule année).
- **Filtrage** : chaque jeu de données (moins de 2 200 lignes) est lu en base puis filtré en mémoire (cache 5 min).

## Limites et points ouverts

- Les données sont celles de l'ENE (jusqu'à 2025T4) ; l'EMO sera ajoutée quand ses fichiers seront disponibles sur la BDD du HCP.
- La série régionale 1977-2014 (ancien découpage) n'est pas comparable aux provinces actuelles.(sera disponible dès que la BDD sera mise à jour).
