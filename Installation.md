# Installation et prise en main

## Prérequis

- +*Python 3.10 ou supérieur+* (testé sous Python 3.12)
- **Git** (Git Bash recommandé sous Windows)
- **GitHub CLI (`gh`)+* (optionnel, utile pour gérer les issues et Pull Requests en ligne de commande)

## 1. Cloner le dépôt

```bash
git clone https://github.com/Groupe3Git/gestion-notes.git)
cd gestion-notes
```

## 2. Créer et activer l'environnement virtuel

### Sous Windows (Git Bash)
```bash
python -m venv .venv
source .venv/Scripts/activate
```

### Sous Linux / macOS
```bash
python3 -m venv .venv
source .venv/bin/activate
```

## 3. Installer le projet et les outils de développement

```bash
pip install -e ".[dev]"
```

## 4. Activer les hooks Git partagés

Une seule fois après le clonage, configurez le répertoire des hooks locaux :

```bash
git config core.hooksPath .githooks
```

## 5. Vérifier l'installation (tests et linter)

```bash
pytest
ruff check .
```

## 6. Utilisation en ligne de commande

Calcul et affichage du classement à partir d'un fichier CSV :

```bash
python -m gestion_notes donnees/exemple.csv
```

Export des résultats dans un fichier CSV :

```bash
python -m gestion_notes donnees/exemple.csv --export classement.csv
```
