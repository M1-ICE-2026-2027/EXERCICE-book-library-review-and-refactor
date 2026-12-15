---
marp: true
theme: course
---

# Module 2 — Le workflow de revue sur GitHub

**Revue de code — Programmation logicielle** · M1 ICE

À la fin de cette séance, vous saurez :

- expliquer le modèle de branches **GitHub Flow** ;
- créer une branche, ouvrir une pull request, lire un diff ;
- décrire le cycle de vie d'une PR, de l'ouverture au merge ;
- comprendre la protection de branches et les revues obligatoires ;
- rédiger une PR claire (titre, description, taille) ;
- organiser un refactoring en **branches courtes**, une par modification.

---

## 1. Rappel — le cycle de base

Vue au Module 1 :

```
branche ──► commits ──► pull request ──► revue ──► merge
```

Ce module détaille chaque étape, et ce qui se passe **autour**.

Le workflow de référence de GitHub s'appelle le **GitHub Flow**.
C'est lui que vous utiliserez en TD.

---

## 2. Le GitHub Flow — le principe

> **`main` est toujours déployable.**
> Tout travail se fait sur une **branche éphémère**, intégrée par **pull request**.

- une branche = une idée (fonctionnalité, correction, exercice) ;
- la branche vit le temps du travail, puis disparaît ;
- tout arrive sur `main` par une PR, après revue.

Simple, robuste, utilisé par des millions de dépôts.

---

## 2. Le GitHub Flow — les 6 étapes

```
1. créer une branche depuis main        (feature/…)
2. commiter ses modifications           (petits commits logiques)
3. pousser la branche                   (git push)
4. ouvrir une pull request              (titre + description)
5. revue : commentaires, corrections    (boucle)
6. merger dans main                     (la branche est supprimée)
```

---

## 3. Une branche, c'est quoi ?

Une branche est un **pointeur vers un commit**.

```sh
git branch               # liste les branches
git switch -c feature/panier        # crée + bascule (ancien : git checkout -b)
git push -u origin feature/panier   # publie la branche
```

Règles de nommage courantes :

- `feature/…` — nouvelle fonctionnalité
- `fix/…` — correction de bug
- `refactor/…` — refactoring, sans changement de comportement
- `docs/…` — documentation
- `2026-M1-ICE-DUPONT-td` — la branche de revue du TD `bookai`

> Le nom de la branche dit **quoi**, le commit dit **pourquoi**.

---

## 4. Le commit — écrire pour le futur

Un commit = une modification **logique et cohérente**.

Message en deux parties :

```
Titre : impératif, ≤ 50 caractères
« Corrige le calcul de la remise quand le panier est vide »

Corps (facultatif) : le pourquoi
« Le prix devenait NaN avec un panier vide ;
  ajoute un garde-fou et un test. »
```

- un commit = une idée cohérente (on évite « wip » et les commits qui mélangent des fichiers sans lien) ;
- on peut **relire l'historique** comme une revue dans le temps.

---

## 5. La pull request — le cœur du workflow

Une PR est une **demande d'intégration** d'une branche dans une autre.

Elle contient :

- le **diff** : toutes les modifications proposées ;
- un **titre** et une **description** (le « dossier » de la PR) ;
- la **conversation** : commentaires, revue, corrections ;
- l'**état** : ouverte, en brouillon, fermée, fusionnée.

La PR est l'endroit où la revue se déroule.

---

## 5. Base et compare

```
base :   main                  (où l'on veut intégrer)
compare : feature/panier       (ce que l'on propose)
```

Le diff affiché = **tout ce que `compare` apporte par rapport à `base`**.

> En TD : base = `main` du dépôt du cours, compare = `2026-M1-ICE-DUPONT-td`
> (votre branche préfixée, poussée depuis le fork du groupe).

La PR en **brouillon** (*draft*) attend encore du travail :
on la finit avant de demander une revue.

---

## 6. Lire un diff

Le diff montre, ligne par ligne :

- lignes **ajoutées** (+), lignes **supprimées** (-) ;
- un peu de **contexte** autour (gris) ;
- les **fichiers** modifiés, renommés, créés, supprimés.

Quelques réflexes :

- lire le diff **fichier par fichier**, du plus important au moins important ;
- se demander, pour chaque ajout : *est-ce nécessaire ?* ;
- les **tests** font partie du diff — on les relit aussi.

> La revue porte sur le diff : c'est là que se trouvent les changements à relire.

---

## 7. Le cycle de vie d'une PR

```
draft ──► open ──► [ review ] ──► changes requested ──► open (corrections)
                       │                │
                       └── approved ◄───┘
                            │
                      merged ──► branche supprimée
                            │
                      closed (sans merge : abandonnée)
```

- **changes requested** : des modifications sont demandées, c'est une étape du cycle ;
- **approved** : le relecteur valide ;
- **merged** : le code entre dans `main` ;
- **closed** : sans merge = abandon (ou doublon).

---

## 8. La revue — trois verdicts

| Verdict | Signification |
|---------|---------------|
| **Comment** | avis sans blocage — la conversation continue |
| **Approve** | prêt à intégrer |
| **Request changes** | blocage : il faut corriger |

Le relecteur peut aussi :

- commenter **en ligne** (sur une ligne précise du diff) ;
- laisser un **résumé** de revue (vision d'ensemble) ;
- **suggérer** un changement (bouton « suggestion ») — l'auteur applique en un clic.

---

## 8. La boucle de correction

```
l'auteur corrige ──► nouveau commit ──► push ──► la PR se met à jour
```

- chaque push met à jour le diff de la PR ;
- les commentaires **déjà résolus** le restent ;
- répondre à chaque commentaire : *corrigé* ou *expliquer pourquoi pas*.

> Une revue qui répond à tout va plus vite.
> Une revue qui ignore les commentaires… s'éternise.

---

## 9. Les checks (CI)

La PR affiche les **checks** : exécutions automatiques sur chaque push.

```
✔ tests passent          ✘ un test échoue
✔ lint OK                 ✘ la compilation échoue
```

- un check **rouge** bloque généralement le merge ;
- l'auteur voit l'échec immédiatement, corrige, re-pousse.

En TD sur `bookai`, la CI lance `ruff` (lint), `pytest` et le build.
Les mêmes commandes tournent en local, depuis `td/` :

```sh
uv run ruff check
uv run pyright
uv run pytest
```

Lancez-les **avant** de pousser : un check rouge se corrige plus vite chez soi.

---

## 10. La protection de branches

Une règle sur `main` peut imposer :

- **au moins une revue approuvée** avant le merge ;
- **les checks verts** obligatoires ;
- l'**interdiction de push direct** (tout passe par une PR).

Pourquoi ?

> Protéger `main`, c'est protéger le code que tout le monde utilise.
> Personne ne pousse directement : tout est revu.

*(Disponible gratuitement sur les dépôts publics.)*

---

## 11. Le merge — trois façons

| Type | Effet sur l'historique |
|------|------------------------|
| **Merge commit** | conserve toutes les branches (historique complet) |
| **Squash and merge** | tout est compressé en **un seul commit** (propre) |
| **Rebase and merge** | rejoue les commits à la suite, sans commit de merge |

Pour un cours ou un petit projet : **squash and merge** —
un commit propre par PR, historique lisible.

Après le merge : **supprimer la branche**.

---

## 12. Les modèles de branches — vue d'ensemble

Trois grandes familles coexistent dans l'industrie :

| Modèle | Principe |
|--------|----------|
| **GitHub Flow** | une branche longue (`main`), des branches de travail éphémères |
| **Git Flow** | deux branches longues + branches de release et de hotfix |
| **Trunk-Based** | une seule branche, des PR très petites et très fréquentes |

Le GitHub Flow vu plus haut est un choix parmi d'autres.
Chaque modèle répond à des contraintes différentes.

---

## 12. Git Flow — le classique

Proposé par Vincent Driessen (2010), très répandu en entreprise.

- **`main`** : les versions publiées ;
- **`develop`** : l'intégration en cours (branche longue) ;
- **`feature/*`** : le travail, fusionné dans `develop` ;
- **`release/*`** : préparation d'une version, vers `main` ;
- **`hotfix/*`** : correctif urgent, directement vers `main`.

---

## 12. Git Flow — avantages et inconvénients

**Avantages**

- séparation stricte : ce qui est développé ≠ ce qui est publié ;
- releases maîtrisées (version + correctifs ciblés) ;
- hotfix possible sans embarquer les fonctionnalités en cours.

**Inconvénients**

- complexe : 5 types de branches, beaucoup de merges ;
- lourd pour une petite équipe ou un cours ;
- branches qui vivent longtemps → conflits plus fréquents.

> À connaître — vous le retrouverez dans les entreprises qui publient des versions planifiées.

---

## 12. Trunk-Based Development — le principe

Tout le monde travaille **directement sur `main`** (le *trunk*).

- PR **très petites** : quelques heures de travail chacune ;
- intégration **continue** : plusieurs merges par jour ;
- branches de travail très courtes, souvent moins d'une journée ;
- les gros chantiers passent par des **feature flags** (code livré mais masqué).

---

## 12. Trunk-Based — avantages et inconvénients

**Avantages**

- conflits **très rares** : personne ne s'éloigne longtemps de `main` ;
- CI en permanence → on sait toujours si le code marche ;
- feedback rapide, déploiement continu possible ;
- revue légère (petits diffs).

**Inconvénients**

- exige une **CI solide** et une discipline d'équipe ;
- difficile sans bons tests automatiques ;
- gros chantiers impossibles sans feature flags ;
- moins adapté aux releases planifiées très versionnées.

---

## 12. Comparaison des trois modèles

| | GitHub Flow | Git Flow | Trunk-Based |
|---|---|---|---|
| Branches longues | 1 (`main`) | 2 (`main`, `develop`) | 1 (`main`) |
| Durée d'une branche de travail | jours | jours à semaines | heures |
| Intégration | par fonctionnalité | par release | continue |
| Conflits | rares | fréquents | très rares |
| Complexité | faible | élevée | faible |
| Release versionnée | non | oui | via tags |

---

## 12. En résumé — et dans ce cours ?

- **GitHub Flow** : simple, universel, pédagogique → **c'est notre modèle en TD** ;
- **Trunk-Based** : les mêmes idées poussées à l'extrême (petites PR, intégration continue) ;
- **Git Flow** : à connaître pour l'entreprise, mais trop lourd ici.

> Le bon modèle dépend du contexte : taille de l'équipe, fréquence des releases, maturité de la CI.

---

## 12. Refactorer : une branche par modification

Un **refactoring** change la structure du code, **sans changer son comportement**.

Sur un projet comme `bookai`, il y a beaucoup à améliorer. Tout corriger dans
une seule branche donne une PR énorme, impossible à relire.

Le principe : **une étape = une branche = une PR**.

- chaque branche part d'un état connu, où les tests passent ;
- elle fait **une** modification (un renommage, une extraction, une suppression) ;
- elle arrive à un état où les tests passent encore ;
- elle est relue, puis fusionnée avant la suivante.

---

## 12. Le cycle d'une branche de refactoring

```
tests verts ──► branche d'étape ──► une modification ──► tests verts
                                                                │
                                              PR courte ◄───────┘
```

Avant de commencer :

```sh
uv run pytest        # noter ce qui passe et ce qui échoue déjà
uv run pyright       # 0 erreur
```

Après chaque modification, les mêmes commandes. Le résultat reste au niveau de départ, ou s'améliore.

> Un test qui passait et qui échoue maintenant signale un comportement changé.
> Un test qui passe du vert au rouge signale un changement de comportement : la modification sort alors du refactoring.

---

## 12. Nommer et enchaîner les branches

Chaque branche représente **une étape**. Une étape part de la branche de l'étape
précédente, jamais de `main` :

```
main ──► 2026-M1-ICE-DUPONT-td          (la branche du groupe)
              │
              └──► 2026-M1-ICE-DUPONT-etape-1-<sujet>
                        │
                        └──► 2026-M1-ICE-DUPONT-etape-2-<sujet>
                                  │
                                  └──► …
```

- la première étape part de `-td` ;
- chaque étape part de l'étape précédente, qui contient déjà tout ce qui précède ;
- la PR d'une étape vise la branche dont elle est issue : le diff ne montre que **cette** étape ;
- une fois la PR fusionnée dans la branche précédente, la suivante repart de cette branche à jour.

À la fin, `-td` contient toutes les étapes. C'est elle que vous proposez à `main`.

```sh
git switch 2026-M1-ICE-DUPONT-td
git switch -c 2026-M1-ICE-DUPONT-etape-1-<sujet>
# … une modification, des tests verts, puis PR vers -td …
git switch -c 2026-M1-ICE-DUPONT-etape-2-<sujet> 2026-M1-ICE-DUPONT-etape-1-<sujet>
```

---

## 12. Refactoring et fonctionnalité : deux PR distinctes

Une PR de refactoring **change la structure** du code, et rien d'autre.

| Dans la même PR | Effet sur la revue |
|-----------------|--------------------|
| renommage + correction d'un bug | le relecteur ne sait plus quel changement est neutre |
| extraction d'une classe + nouvelle règle métier | impossible de vérifier « même comportement » |
| un seul type de modification | le diff se lit vite, les tests suffisent à valider |

Si vous trouvez un bug en chemin : notez-le, **ouvrez une autre branche**.

Messages de commit : un commit par modification, qui dit **quoi** a changé.

---

## 12. Étapes chaînées et conflits

Une étape qui change après coup entraîne les suivantes. Si `etape-1` reçoit une
correction, `etape-2` doit être rebasée sur la nouvelle version :

```sh
git switch 2026-M1-ICE-DUPONT-etape-2-<sujet>
git rebase 2026-M1-ICE-DUPONT-etape-1-<sujet>
```

- fusionner **tôt** : une étape ouverte longtemps retarde toutes les suivantes ;
- un conflit se règle dans l'étape où il apparaît, pas dans la suivante ;
- une étape fusionnée ne se modifie plus : la correction part dans une nouvelle étape.

> Chaque étape petite et fusionnée tôt : c'est l'idée du Trunk-Based,
> appliquée à l'intérieur de votre groupe.

---

## 13. La taille d'une PR

> Une PR **petite** est revue plus vite, plus soigneusement, et avec moins de conflits.

Repères issus de l'industrie :

- **Google (2018)** : les revues de moins de 200-400 lignes sont les plus efficaces ;
- une PR = **une idée** (une fonctionnalité, une correction) ;
- trop grosse ? → la **découper** en plusieurs PR successives.

Les PR énormes découragent le relecteur — et la revue devient superficielle.

---

## 14. Titre et description — les bonnes pratiques

**Titre** (impératif, court) :

```
Corrige le total quand le panier est vide
```

**Description** — le « dossier » de la PR :

- **Quoi** : ce que fait la PR, en une phrase ;
- **Pourquoi** : le problème résolu, le contexte ;
- **Comment** : les choix techniques importants ;
- **Tests** : ce qui a été vérifié, ce qui reste à vérifier.

C'est la première chose que lit le relecteur. Soignez-la.

---

## 15. Checklist de l'auteur — avant d'ouvrir la PR

- [ ] auto-revue du diff (Module 1) ;
- [ ] tests passent localement ;
- [ ] pas de code mort, pas de commentaire oublié ;
- [ ] titre et description complets ;
- [ ] PR petite et ciblée ;
- [ ] relecteurs désignés (si pertinent).

> Une PR propre, c'est du temps gagné pour le relecteur —
> et une revue de meilleure qualité pour vous.

---

## 16. Les conventions d'équipe

Une équipe formalise ses habitudes dans le dépôt :

- **PR template** : le corps de PR pré-rempli (c'est le cas dans ce cours) ;
- **labels** : `bug`, `wip`, `review me`… ;
- **assignee** : qui porte la PR ;
- **reviewers** : qui doit relire.

> La revue de code repose sur des outils et sur un ensemble de
> **conventions** que l'équipe se donne.

---

## 17. Récapitulatif — le workflow complet

```
main ──► branche ──► commits ──► push ──► PR (titre + description)
   ▲                                      │
   │                                   review (checks + commentaires)
   └── merge ── approve ◄── corrections ◄┘
```

- `main` protégée, toujours déployable ;
- tout passe par une PR revue ;
- petite PR, description claire, réponse aux commentaires ;
- refactoring : une branche par étape, émise de la précédente, tests verts avant et après.

C'est **exactement** ce que vous ferez en TD.

---

## 18. Questions de compréhension

1. Pourquoi `main` doit-elle toujours rester déployable ?
2. Quelles sont les 6 étapes du GitHub Flow ?
3. Quelle est la différence entre *request changes* et *approve* ?
4. Quels sont les trois types de merge ? Lequel recommander pour un petit projet ?
5. Pourquoi une PR trop grosse est-elle un problème ?
6. Que contient une bonne description de PR ?
7. Que signifie « protéger la branche `main` » ? Donnez deux règles typiques.
8. Dans le diff d'une PR, que regardez-vous en premier ? Pourquoi ?
9. Git Flow ou Trunk-Based : quel modèle pour une équipe de 3 étudiants sur un projet de cours ? Justifiez.
10. Citez un avantage et un inconvénient de Git Flow, puis de Trunk-Based.
11. Qu'est-ce qu'un refactoring ? Quelle vérification le distingue d'une modification de fonctionnalité ?
12. Pourquoi une étape ne doit-elle contenir qu'une seule modification ?
13. Une étape 3 part de quelle branche, et vers quelle branche sa PR pointe-t-elle ?
14. Vous découvrez un bug en plein refactoring. Que faites-vous ?

---

## Pour aller plus loin

- **Module 3** — que chercher dans une revue : la checklist, dans l'ordre de priorité
- **Module 4** — communiquer une revue : ton, feedback constructif, anti-patterns
- **TD** — mise en pratique immédiate du workflow (branche préfixée + PR vers `main`, puis branches de refactoring)
