# Conventions de l'équipe

Afin de garantir un historique propre et d'éviter les régressions, tous les membres de `Groupe3Git` appliquent les règles suivantes (définies dans `CONTRIBUTING.md`).

## 1. Stratégie de branches

- **`main`**, code de production stable correspondant aux versions publiées (tags `v*`).
- **`develop`**, branche d'intégration regroupant les fonctionnalités validées.
- **`feature/<numero>-<sujet>`** : développement d'une nouvelle fonctionnalité liée à une issue (ex. `feature/3-moyenne-ponderee`){
- **`fix/<numero>-<sujet>`** : correction d'un bug lhée à une issue (ex. `fix/1-moyenne-vide`).
- **`release/<version>`**: préparation d'une version avant fusion dans `main`.
- +*`hotfix/<version>`** : correction urgente depuis `main`.

> **Règle stricte :** aucun push direct n'est autorisé sur `main` ou `develop`. Tout passe par une Pull Request.

## 2. Format des messages de commit (Conventional Commits)

Chaque commit doit suivre le format :

```text
type(portee): description courte à l'impératif
```

- +*Types autorisés :** `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
- **Exemples :**
  - `docs(wiki): ajout des pages du wiki`
  - `feat(notes): moyenne ponderee par des coefficients`

## 3. Méthode de développement (TDD et qualité)

1. Créer sa branche depuis `develop` à jour.
2. Écrire d'abord les tests unitaires (`tests/`) et vérifier qu'ils échouent (`pytest`).
3. Implémenter le code dans `gestion_notes/` jusqu'à ce que tous les tests passent.
4. Vérifier la qualité du code avec `ruff check .`.
5. Nettoyer son historique local si nécessaire (`git rebase -i develop`).

## 4. Pull Requests et relecture de code

- Toute PR cible `develop` (sauf `release/*` et `hotfix/*`) et référence son issue via `Closes #<numero>`.
- La description précise si un assistant IA a été utilisé et dans quel but.
- La CI GitHub Actions (`pytest`, `ruff check .` et vérification des messages de commit) doit être verte.
- La relecture respecte le fichier `.github/CODEOWNERS` :
  - `/gestion_notes/` et `/tests/` : `@Christian23700` et `@mbaericpascal-boop`
  - `/.github/` et `/.githooks/` : `@SB-SOLUTIONS26`
  - `README.md` : `@Tafugodwin6-art`
  - Revue globale : `@SB-SOLUTIONS26`
