# AGENTS.md — Conventions du projet

## Workflow de travail

- **Commit et push après chaque étape qui fonctionne.**

Cours « Revue de code » (Bachelor informatique, programmation logicielle).
Langue : français. Exemples : Python.

## Format des supports de cours

- Les fichiers `cours/*.md` sont rédigés **comme des slides** : contenu bien
  **aéré**, espacé, une idée par section, listes à puces courtes.
- Les slides sont séparées par `---` ; frontmatter `marp: true`.
- **Outil de génération : Marp CLI** (slides + PDF) — commandes dans
  `OUTILLAGE-PROF.md`.
- Chaque module liste ses objectifs pédagogiques en tête de fichier.
- Un module = un fichier ; le TD vit dans `td/`.
- Les modules de cours sont **indépendants du langage** : les spécificités
  Python sont regroupées dans le Module 5 (et mises en pratique en TD).

## Structure du dépôt

- `main` : contenu du cours (`cours/`, `td/` consignes, `templates/`,
  `scripts/`, et à la racine : `README.md`, `ETUDIANTS.md`, `INSTALLATION.md`).
- `td/` : énoncé, guide de revue et code Python à revoir.
- Les étudiants travaillent en groupes, par **fork + PR vers `main`**.

## Conventions pédagogiques

- Travail par groupes ; préfixe obligatoire
  `<année>-<etablissement>-<groupe>` (groupe = nom de famille du porteur).
- Fiche `ETUDIANTS.md` à la racine : membres (nom + pseudo GitHub) et note
  (section réservée à l'enseignant).
- Notation **manuelle** des PR. Pas d'autograding. La CI
  (`.github/workflows/ci.yml`) lance `ruff`, `pyright`, `pytest` et le build
  sur `td/`.
- Suivi des rendus : `scripts/check-submissions.sh` (branche par défaut :
  `main`).

## État d'avancement

- Module 1 rédigé. Modules 2-6 à rédiger (plan dans `README.md`).
- TD : revue guidée dans `td/` (projet `bookai`).
