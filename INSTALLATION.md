# Installation de votre environnement : uv et Python

Ce document vous aide à installer **uv** sur votre machine. `uv` installe
lui-même la bonne version de Python et les dépendances du projet.

---

## 1. Qu'est-ce que uv ?

**uv** est un outil unique qui remplace `pip`, `venv` et la gestion des
versions de Python.

- Il installe la version de Python demandée par le projet (3.12 ou plus).
- Il crée un environnement virtuel `.venv` dans le dossier du projet.
- Il installe les dépendances listées dans `pyproject.toml`, aux versions
  figées dans `uv.lock`.
- Il lance les outils du projet avec `uv run <commande>`.

Les outils utilisés dans le TD :

| Outil | Rôle |
|-------|------|
| `pytest` | exécute les tests du dossier `tests/` |
| `pytest-cov` | mesure la couverture de code |
| `ruff` | lint et formatage |
| `pyright` | vérifie les annotations de types (mode strict) |

---

## 2. Vérifier si uv est déjà installé

Ouvrez un terminal (PowerShell sous Windows, Terminal sous macOS ou Linux) :

```sh
uv --version
```

Si la commande répond (ex. `uv 0.11.x`), passez à la section 5. Sinon,
installez uv selon votre système.

---

## 3. Windows

Dans PowerShell :

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

ou avec winget :

```powershell
winget install astral-sh.uv
```

Fermez puis rouvrez le terminal, puis vérifiez avec `uv --version`.

---

## 4. macOS et Linux

Avec le script officiel :

```sh
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Sous macOS, Homebrew convient aussi :

```sh
brew install uv
```

Fermez puis rouvrez le terminal, puis vérifiez avec `uv --version`.

---

## 5. Premiers pas dans le projet

Depuis le dossier `td/` du dépôt :

```sh
uv sync                       # installe Python, l'environnement et les dépendances
uv run pytest                 # lance les tests
uv run pytest --cov=bookai --cov-report=term-missing   # tests et couverture
uv run ruff check             # lint
uv run ruff format --check    # vérifie le format (sans --check : reformate)
uv run pyright                # vérifie les types
```

Tout enchaîner, comme la CI :

```sh
uv sync --locked && uv run ruff check && uv run ruff format --check \
  && uv run pyright && uv run pytest
```

---

## 6. En cas de problème

| Problème | Solution |
|----------|----------|
| « uv : commande introuvable » juste après l'installation | Fermer et rouvrir le terminal : le `PATH` se met à jour au redémarrage |
| Téléchargements bloqués (proxy d'école) | Définir `HTTPS_PROXY` avec l'adresse du proxy (renseignements auprès de l'administrateur) |
| `uv sync --locked` échoue | `uv.lock` est en désaccord avec `pyproject.toml` : lancer `uv lock` puis commiter `uv.lock` |
| Une autre version de Python est utilisée | Laisser uv choisir : `uv sync` installe celle qui convient |
| Un avertissement sur `VIRTUAL_ENV` | Une autre venv est active dans le terminal : la fermer avec `deactivate` |
