# Revue de code 2026 ICE

Cours pour les étudiants de **M1 ICE** sur les **revues de code** : pourquoi
elles sont indispensables, comment les mener, et comment les pratiquer avec les
outils réels de l'industrie (Git, GitHub, pull requests).

- **Langage des exemples :** Python 3.12
- **Public :** M1 ICE
- **Format :** cours magistral + travaux dirigés (TD)
- **Outillage :** GitHub, `uv`, `pytest`, `ruff`, `pyright`

---

## Objectifs pédagogiques

À l'issue du cours, l'étudiant sait :

1. **Expliquer** ce qu'est une revue de code et argumenter son importance
   (qualité, coût, partage de connaissance, sécurité).
2. **Distinguer** l'auto-revue de la revue en équipe et leurs enjeux.
3. **Mener** une revue sur GitHub : ouvrir une pull request, lire un diff,
   commenter en ligne, approuver ou demander des modifications.
4. **Identifier** les problèmes courants dans du code Python : typage,
   `None`, gestion d'erreurs, `async`/`await`, lisibilité, maintenabilité,
   tests.
5. **Communiquer** un feedback constructif : parler du code, jamais de la
   personne ; expliquer le *pourquoi* ; reconnaître ce qui est bien fait.
6. **Définir et suivre** une checklist de revue adaptée au contexte.

## Plan du cours

### Partie cours

| Module | Titre | Contenu |
|--------|-------|---------|
| 1 | **Pourquoi relire le code ?** | Définition, chiffres, bénéfices, auto-revue et revue d'équipe, bases du workflow GitHub |
| 2 | **Le workflow de revue** | Branches, pull requests, diff, commentaires, approbation, merge ; GitHub Flow |
| 3 | **Que chercher dans une revue** | Correction, design, lisibilité, tests, sécurité ; ordre de priorité |
| 4 | **Communiquer une revue** | Feedback constructif, ton, taille des PR, anti-patterns de revue |
| 5 | **Revue de code en Python** | Types, `None`, exceptions, `async`/`await`, `pyright`, `ruff` |
| 6 | **Sécurité et outils** | Checklist sécurité, secrets, dépendances, revue assistée par outils et IA |

### Partie TD

Le TD tient dans le dossier [`td/`](td/) : un petit projet Python (une
bibliothèque de prêt de livres) à relire, annoter et améliorer. Les étudiants
travaillent par groupes, forkent le dépôt, ouvrent une **pull request** et y
déposent leur revue : annotations en ligne, puis corrections en commits.

Le guide [`td/GUIDE-REVUE.md`](td/GUIDE-REVUE.md) décrit les familles de défauts
à reconnaître, avec des exemples tirés d'un autre domaine.

Les tests de nommage (`td/tests/test_naming.py`) échouent au départ. Ils
servent de point de départ et ne comptent pas dans la note.

### Évaluation

- **Notation manuelle** : l'enseignant note chaque PR (pertinence des
  commentaires, qualité des corrections, justification du *pourquoi*, ton,
  complétude).
- **Suivi des rendus** : la liste des pull requests ouvertes indique qui a
  rendu. Le script `scripts/check-submissions.sh` produit le récapitulatif.

## Comment fonctionne le cours

Tout se passe sur GitHub, comme dans l'industrie.

```
Enseignant                          Étudiant
──────────                          ────────
dépôt : code à revoir (td/)  ──►    forke le dépôt
+ énoncé (td/README.md)             crée sa branche depuis main
                                    ouvre une PR vers main
                                    = le code à revoir apparaît dans le diff
                                    annote chaque problème (commentaires
                                    en ligne sur le diff)
                                    corrige et pousse (commits)
                                    complète le corps de la PR (modèle)
liste les PR ouvertes  ◄────────    PR ouverte = exercice rendu
note chaque PR à la main
```

Le détail des commandes est dans [`td/README.md`](td/README.md).

## Structure du dépôt

```
├── README.md              ← ce fichier
├── ETUDIANTS.md           ← fiche équipe obligatoire (membres + note)
├── INSTALLATION.md        ← installation de Python et de uv
├── OUTILLAGE-PROF.md      ← génération des slides et PDF (Marp CLI)
├── cours/                 ← supports de cours (markdown, format slides)
├── td/                    ← énoncé, guide de revue, code à revoir
│   ├── README.md
│   ├── GUIDE-REVUE.md
│   ├── pyproject.toml
│   ├── src/bookai/
│   └── tests/
├── templates/             ← checklist de revue
├── scripts/               ← outils pour l'enseignant (suivi des rendus)
└── .github/
    ├── pull_request_template.md   ← modèle de PR
    └── workflows/ci.yml          ← lint, types, tests, build
```

## Licence et réutilisation

Matériel de cours librement réutilisable pour l'enseignement. Les exemples de
code sont en Python et s'appuient uniquement sur des outils open source.
