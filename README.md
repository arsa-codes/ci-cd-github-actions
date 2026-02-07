# 🎯 Automatisation & CI/CD avec GitHub Actions

## Description
Ce projet démontre la mise en place d’une chaîne d'intégration et de déploiement continus (CI/CD).
À chaque modification du code (push), GitHub Actions déclenche automatiquement un pipeline de vérification.

## Contenu du dépôt
- **.github/workflows/ci.yml** : Le fichier de configuration du pipeline.
- **Dockerfile** : Instructions pour conteneuriser l'application.
- **src/** & **package.json** : Application Node.js simple pour la démonstration.

## Étapes du Pipeline (Workflow)

Le pipeline est défini dans `ci.yml` et comprend deux jobs principaux :

### 1. Quality Check (Job: quality-check)
Ce job tourne sur un environnement Ubuntu et effectue :
- **Install** : Installation des dépendances.
- **Lint** : Analyse statique du code pour vérifier la syntaxe.
- **Test** : Exécution des tests unitaires (simulés ici).
- **Build** : Compilation de l'application.

### 2. Docker Build (Job: docker-build)
Ce job dépend du succès du précédent (`needs: quality-check`).
- Il construit l'image Docker de l'application en utilisant le `Dockerfile`.
- Il tague l'image avec le SHA du commit Git pour la traçabilité.

## Voir le résultat
Allez dans l'onglet **Actions** de ce dépôt pour voir le pipeline s'exécuter en temps réel (vert = succès).
