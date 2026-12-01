# Journal des incidents

Cette page recense les incidents techniques et organisationnels rencontrés lors du développement de `gestion-notes` ainsi que les actions correctives mises en œuvre.

## Incident 1 : Absence initiale des droits d'écriture (`Write`) pour les contributeurs

- **Date :** 30 novembre 2026
- **Symptômes :** Impossibilité de pousser des branches directement sur `Groupe3Git/gestion-notes`, de s'assigner des issues (`ReplaceActorsForAssignable`) et d'accéder au dépôt Wiki.
- **Cause :** Les membres de l'équipe n'avaient pas encore été ajoutés comme collaborateurs avec le rôle `Write` dans les paramètres de l'organisation.
- **Résolution :**
  1. Contournement immédiat via un workflow **fork + upstream** (`christian23700/gestion-notes-1`) permettant d'ouvrir les PRs #17 et #18 sans bloquer le développement.
  2. Attribution des permissions `Write` par le chef de dépôt (`SBS-SOLUTIONS26`), débloquant l'assignation des issues (#3, #4, #15), l'approbation des PRs et l'édition du Wiki.

## Incident 2 : Conflit de fusion prévu sur `gestion_notes/notes.py` (Issues #1 et #3)

- **Date :** 30 novembre 2026
- **Symptômes :** Les issues #1 (gestion d'une liste vide dans `moyenne`) et #3 (ajout du paramètre `coefficients=None` dans `moyenne`) modifient la même fonction `moyenne()` du fichier `gestion_notes/notes.py`.
- **Cause :** Deux développements parallèles sur la même signature de fonction.
- **Résolution :**
  1. Coordination de l'ordre de fusion : intégration prioritaire de la correction de bug (#1) dans `develop`.
  2. Rebase de la branche `feature/3-moyenne-ponderee` sur `upstream/develop` (`git rebase upstream/develop`) afin de combiner la levée de `ValueError` sur liste vide avec le calcul pondéré, suivi de la validation complète par `pytest` et `ruff check .`.

## Incident 3 : Synchronisation de l'intégration continue (CI) et des hooks partagés

- **Date :** 30 novembre 2026
- **Symptômes :** Les premįres Pull Requests (#17 et #18) ont été ouvertes avant la fusion de `ci.yml` (#12) et des hooks `5.githooks` (#11).
- **Cause :** Développement simultané de l'outillage DevOps par le chef de dépôt et des premįres fonctionnalités métier.
- **Résolution :** Relecture croisée des PRs #19 (CI) et #20 (organisation/`CONTRIBUTING.md`), puis activation locale des hooks (`git config core.hooksPath .githooks`) et rebasage des branches ouvertes sur `develop` pour déclencher la CI avant la fusion finale.
