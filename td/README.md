# Travaux dirigés : revue de code

Vous revoyez `bookai`, une petite bibliothèque de prêt de livres, dans
`td/src/bookai/`. Le code contient **25 défauts**. Vous les corrigez **un par un**,
chacun dans sa **branche** et sa **pull request**.

Le guide [`GUIDE-REVUE.md`](GUIDE-REVUE.md) décrit les défauts. Lisez-le avant de
commencer.

## En bref

- **25 étapes**, une par défaut, dans l'ordre du guide.
- **15 étapes sont nécessaires pour réussir** : elles sont marquées ★ dans le
  tableau. Les 10 autres sont facultatives, mais elles améliorent votre note.
- **Une étape = une branche = une pull request.**
- Chaque branche part de la **dernière étape réalisée** avant elle.
- Le rendu, ce sont vos pull requests, listées dans `ETUDIANTS.md`.

---

## 1. Groupe et préfixe

- Les étudiants se regroupent (taille fixée par l'enseignant, ex. 2 à 3).
- Un **porteur** par groupe. C'est lui qui **forke** le dépôt.
- Les autres membres sont **collaborateurs** du fork.

Le **préfixe** du groupe est `<année>-<établissement>-<groupe>`, où `<groupe>`
est le **nom de famille du porteur**, sans accent, en majuscules.

| Élément | Format | Exemple |
|---------|--------|---------|
| Préfixe | `2026-M1-ICE-DUPONT` | |
| Branche de départ | `<préfixe>-td` | `2026-M1-ICE-DUPONT-td` |
| Branche d'étape | `<préfixe>-etape-NN-<sujet>` | `2026-M1-ICE-DUPONT-etape-01-abreviations` |
| Titre de PR | `<préfixe> — étape NN — <défaut>` | `2026-M1-ICE-DUPONT — étape 01 — Abréviations cryptiques` |

Le numéro d'étape a deux chiffres (`01`, `02`… `25`).

## 2. Préparation (une seule fois)

### a. Forker le dépôt

Sur github.com, ouvrir le dépôt du cours, puis **Fork**.

### b. Ajouter les membres

Dans le fork : **Settings → Collaborators**, ajouter le pseudo GitHub de chaque
membre. Chaque membre accepte l'invitation reçue par e-mail.

### c. Cloner et créer la branche de départ

```sh
git clone https://github.com/<porteur>/<nom-du-depot>.git
cd <nom-du-depot>
git switch -c 2026-M1-ICE-DUPONT-td
git push -u origin 2026-M1-ICE-DUPONT-td
```

Remplacer `2026-M1-ICE-DUPONT` par le préfixe de votre groupe.

### d. Installer l'environnement

Voir [`../INSTALLATION.md`](../INSTALLATION.md), puis :

```sh
cd td
uv sync
uv run pytest
```

Certains tests échouent au départ. Les **tests de nommage**
(`tests/test_naming.py`) disent quels noms le code devrait avoir. Ils ne comptent
pas dans la note.

### e. Remplir `ETUDIANTS.md`

Renseigner le préfixe, le porteur et les membres. Ne pas toucher à la section
**Note**.

```sh
git add ETUDIANTS.md
git commit -m "ETUDIANTS : identification du groupe"
git push
```

## 3. Les 25 étapes

Les étapes **★** sont nécessaires pour réussir.

### Niveau 1 : nommage, syntaxe, portée locale

| | Étape | Défaut | Branche |
|-|-------|--------|---------|
| ★ | 01 | Abréviations cryptiques | `etape-01-abreviations` |
| | 02 | Variable inutilisée | `etape-02-variable-inutilisee` |
| | 03 | Commentaire qui décrit le passé | `etape-03-commentaire-passe` |
| ★ | 04 | Nombres magiques | `etape-04-nombres-magiques` |
| | 05 | Paramètre inutilisé | `etape-05-parametre-inutilise` |
| ★ | 06 | Valeur optionnelle forcée | `etape-06-valeur-optionnelle-forcee` |
| | 07 | Type élargi puis `cast` | `etape-07-type-elargi-cast` |

### Niveau 2 : restructuration d'une méthode

| | Étape | Défaut | Branche |
|-|-------|--------|---------|
| ★ | 08 | Pyramide de `if/else` | `etape-08-pyramide-if-else` |
| | 09 | Code en flèche avec gardes redondantes | `etape-09-gardes-redondantes` |
| ★ | 10 | Getters et setters qui n'encapsulent rien | `etape-10-getters-setters` |
| ★ | 11 | Test instable | `etape-11-test-instable` |
| | 12 | Variable locale promue en attribut | `etape-12-variable-promue` |
| ★ | 13 | `Exception` générique pour des règles métier | `etape-13-exception-generique` |

### Niveau 3 : duplication et branchements

| | Étape | Défaut | Branche |
|-|-------|--------|---------|
| ★ | 14 | Code dupliqué | `etape-14-code-duplique` |
| | 15 | Tâche asynchrone lancée et oubliée | `etape-15-tache-oubliee` |
| ★ | 16 | Méthode qui cumule les défauts | `etape-16-methode-cumul` |
| ★ | 17 | Replis incohérents | `etape-17-replis-incoherents` |
| | 18 | Formule d'un collaborateur réécrite | `etape-18-formule-reecrite` |

### Niveau 4 : design et flux de données

| | Étape | Défaut | Branche |
|-|-------|--------|---------|
| ★ | 19 | « Tell, don't ask » | `etape-19-tell-dont-ask` |
| | 20 | `dict` en mémoire à la place d'une source de données | `etape-20-dict-memoire` |
| ★ | 21 | Obsession des primitives | `etape-21-primitives` |

### Niveau 5 : architecture

| | Étape | Défaut | Branche |
|-|-------|--------|---------|
| ★ | 22 | Mémoire et base qui divergent | `etape-22-memoire-base` |
| | 23 | Liste qui grandit indéfiniment | `etape-23-liste-croissante` |
| ★ | 24 | Classe qui s'occupe du travail d'une autre | `etape-24-classe-intruse` |
| ★ | 25 | Classe fourre-tout | `etape-25-classe-fourre-tout` |

## 4. Faire une étape

Le principe : chaque étape part de la **dernière étape réalisée** avant elle.
Pour l'étape 01, c'est `<préfixe>-td`. Si l'étape 02 est facultative et que vous ne
la faites pas, l'étape 03 part de l'étape 01.

### a. Créer la branche

```sh
git switch <branche-de-l-etape-precedente>
git switch -c 2026-M1-ICE-DUPONT-etape-NN-<sujet>
```

### b. Corriger le défaut

- Corrigez **un** défaut, et seulement celui-là.
- Après chaque correction, depuis `td/` :

```sh
uv run pyright                # doit rester à 0 erreur
uv run pytest                 # ne doit pas empirer
uv run ruff check             # signale une partie des défauts
uv run ruff format            # formate le code
```

- Vérifiez que la couverture ne diminue pas :

```sh
uv run pytest --cov=bookai --cov-report=term-missing
```

### c. Commiter et pousser

Un commit nomme le défaut corrigé :

```sh
git add .
git commit -m "<Nom du défaut> : ce qui a été corrigé"
git push -u origin 2026-M1-ICE-DUPONT-etape-NN-<sujet>
```

### d. Ouvrir la pull request

Sur le fork, **Pull requests → New pull request** :

- **base :** la branche de l'étape précédente (ou `<préfixe>-td` pour l'étape 01) ;
- **compare :** la nouvelle branche d'étape ;
- **titre :** `<préfixe> — étape NN — <défaut>` ;
- **corps :** compléter le modèle fourni automatiquement.

Le diff de la PR ne montre que la correction de cette étape.

### e. Passer à l'étape suivante

Partez de la branche que vous venez de pousser pour l'étape suivante, sauf si
vous sautez une étape facultative. Une étape fusionnée ne se modifie plus : une
correction tardive part dans une nouvelle étape.

## 5. Annoter le code

Dans l'onglet **Files changed** de la PR, cliquez sur une ligne pour la
commenter. **Un commentaire = un problème**, avec le *pourquoi*. Appliquez la
[checklist de revue](../templates/checklist-revue.md).

## 6. Règles du jeu

- `uv run pyright` reste vert après chaque correction.
- `uv run pytest` ne doit pas empirer.
- N'ajoutez pas de dépendance au projet.
- Un défaut par étape, un commit par défaut corrigé.
- Attitudes du Module 1 : parler du code, pas de la personne ; expliquer le
  *pourquoi* ; suggérer plutôt qu'imposer.

## 7. Rendre

- Laissez les **pull requests ouvertes** : elles forment le rendu.
- Dans `ETUDIANTS.md`, section **Rendu**, listez le lien de chaque PR
  d'étape faite. Commitez et poussez.
- Déposez le lien de `ETUDIANTS.md` à l'endroit indiqué par l'enseignant.

## 8. Grille de notation

| Critère | Points |
|---------|--------|
| Commentaires pertinents (vrai problème identifié) | /4 |
| Commentaires justifiés (le *pourquoi* est expliqué) | /3 |
| Corrections proposées (réelles, pas cosmétiques) | /4 |
| Ton constructif (sur le code, suggestions) | /2 |
| Complétude (étapes ★ faites, cas limites vus) | /3 |
| Corps de PR clair (contexte, choix, difficultés) | /2 |
| `ETUDIANTS.md` complet (membres, liens) | /2 |

Les tests de nommage ne comptent pas dans la note. La note de chaque membre est
reportée dans `ETUDIANTS.md`, section **Note**.

## 9. Suivi (côté enseignant)

```sh
scripts/check-submissions.sh            # groupes ayant ouvert une PR
```

**Saisie des notes :** dans `ETUDIANTS.md` de la PR de la dernière étape faite
par le groupe, section **Note**, sur la branche de cette PR.
