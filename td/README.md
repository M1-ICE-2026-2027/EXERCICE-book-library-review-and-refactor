# Travaux dirigés : revue de code

Le TD se déroule **entièrement sur GitHub**, avec le workflow industriel :
*branche → pull request → revue → corrections*. Chaque **groupe** rend sa
revue sous forme de **pull request** sur le dépôt du cours.

Le code à revoir est un petit projet Python, `bookai` (une bibliothèque de
prêt de livres), dans `src/bookai/`. Le guide [`GUIDE-REVUE.md`](GUIDE-REVUE.md)
décrit les familles de défauts à reconnaître.

## 1. Organisation : le travail se fait par groupes

- Les étudiants se regroupent (taille fixée par l'enseignant, ex. 2-3).
- Chaque groupe désigne un **porteur** : c'est lui qui **forke** le dépôt.
- **Un fork et une PR par groupe.** Les membres rejoignent le fork du porteur
  comme collaborateurs.

## 2. Consignes de nommage : le préfixe

Tout le rendu du groupe porte le préfixe **`<année>-<établissement>-<groupe>`**,
où `groupe` est le **nom de famille du porteur** (sans accent, en majuscules).

| Élément | Format | Exemple |
|---------|--------|---------|
| Préfixe | `2026-M1-ICE-DUPONT` | |
| Branche | `<préfixe>-td` | `2026-M1-ICE-DUPONT-td` |
| Titre de PR | `<préfixe> — TD — revue de bookai` | `2026-M1-ICE-DUPONT — TD — revue de bookai` |

## 3. La fiche `ETUDIANTS.md` (obligatoire, notée)

Le fichier **`ETUDIANTS.md`** est fourni à la racine du dépôt. Il doit être
**rempli et présent dans la PR** :

- membres du groupe (nom d'état civil et pseudo GitHub) ;
- rôle de chacun (porteur ou membre) ;
- lien de la PR.

La section **Note** est réservée à l'enseignant. Un `ETUDIANTS.md` absent ou
incomplet rend le rendu incomplet.

## 4. Déroulé, étape par étape

### Étape 1 : le porteur forke le dépôt

Sur github.com, ouvrir le dépôt du cours puis cliquer sur **Fork**.

### Étape 2 : le porteur ajoute les membres

Fork → **Settings** → **Collaborators** : ajouter le pseudo GitHub de chaque
membre. Chaque membre accepte l'invitation reçue par e-mail.

### Étape 3 : cloner et créer la branche

```sh
git clone https://github.com/<porteur>/<nom-du-depot>.git
cd <nom-du-depot>
git checkout -b 2026-M1-ICE-DUPONT-td
```

(remplacer `2026-M1-ICE-DUPONT` par le préfixe du groupe)

### Étape 4 : installer l'environnement

Voir [`../INSTALLATION.md`](../INSTALLATION.md), puis :

```sh
cd td
uv sync
uv run pytest
```

Certains tests échouent au départ. Les **tests de nommage**
(`tests/test_naming.py`) servent de point de départ : ils disent quels noms le
code devrait avoir. Ils ne comptent pas dans la note.

### Étape 5 : remplir `ETUDIANTS.md`

Renseigner le préfixe, le porteur et les membres. Ne pas toucher à la section
Note.

```sh
git add ETUDIANTS.md
git commit -m "ETUDIANTS : identification du groupe"
```

### Étape 6 : ouvrir la pull request

github.com → le fork du groupe → **Pull requests** → **New pull request** :

- **base :** la branche `main` du dépôt du cours ;
- **compare :** `2026-M1-ICE-DUPONT-td` (depuis le fork) ;
- **titre :** `2026-M1-ICE-DUPONT — TD — revue de bookai` ;
- **corps :** compléter le modèle fourni automatiquement.

### Étape 7 : annoter le code (la revue)

Dans l'onglet **Files changed** de la PR, cliquer sur une ligne pour la
commenter. **Un commentaire = un problème**, avec le *pourquoi*.

### Étape 8 : corriger, vérifier, pousser

Après chaque correction, depuis `td/` :

```sh
uv run pyright                # doit rester à 0 erreur
uv run pytest                 # ne doit pas empirer
uv run ruff check             # signale une partie des défauts
uv run ruff format            # formate le code
```

Vérifier que la couverture de code ne diminue pas :

```sh
uv run pytest --cov=bookai --cov-report=term-missing
```

Puis commiter, avec un message qui nomme le défaut corrigé :

```sh
git add .
git commit -m "<Nom du défaut> : ce qui a été corrigé"
git push origin 2026-M1-ICE-DUPONT-td
```

La PR se met à jour à chaque push.

### Étape 9 : rendre

- Laisser la PR **ouverte** : c'est le rendu.
- Coller le **lien de la PR** dans la section « Rendu » de `ETUDIANTS.md`,
  commiter et pousser.
- Déposer le lien à l'endroit indiqué par l'enseignant.

## 5. Règles du jeu

- `uv run pyright` reste vert après chaque correction.
- `uv run pytest` ne doit pas empirer.
- N'ajoutez pas de dépendance au projet.
- Un commit par défaut corrigé.
- Appliquez la [checklist de revue](../templates/checklist-revue.md).
- Attitudes du Module 1 : parler du code, pas de la personne ; expliquer le
  *pourquoi* ; suggérer, ne pas imposer.

## 6. Suivi des rendus (côté enseignant)

```sh
scripts/check-submissions.sh            # PR ouvertes = groupes ayant rendu
```

**Saisie des notes :** dans la PR du groupe, ouvrir `ETUDIANTS.md` (onglet
*Files changed*), cliquer sur l'icône crayon pour éditer le fichier sur la
branche de la PR, remplir la section **Note** (note /20 et remarques par
étudiant) et valider. Le commit de note fait partie de la PR : l'étudiant voit
sa note en se connectant. La note peut aussi être déposée en commentaire de
revue de la PR.

## 7. Grille de notation

| Critère | Points |
|---------|--------|
| Commentaires pertinents (vrai problème identifié) | /4 |
| Commentaires justifiés (le *pourquoi* est expliqué) | /3 |
| Corrections proposées (réelles, pas cosmétiques) | /4 |
| Ton constructif (sur le code, suggestions) | /2 |
| Complétude (checklist couverte, cas limites vus) | /3 |
| Corps de PR clair (contexte, choix, difficultés) | /2 |
| `ETUDIANTS.md` complet (membres, lien) | /2 |

Les tests de nommage ne comptent pas dans la note. La note de chaque membre est
reportée dans `ETUDIANTS.md` (section Note).
