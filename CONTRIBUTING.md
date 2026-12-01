# Guide de contribution — Gestion-notes

- Chaque membre configure son identité Git avec son propre nom et l'e-mail associé à son compte GitHub (`git config user.name` et `git config user.email`). En cas de travail en binôme sur le même poste, ajouter `Co-authored-by: Nom <email>` en fin de message.
- Aucun push direct sur `main` ni sur `develop` : tout passe par une Pull Request relue et approuvée par un autre membre.
- Interdiction de `git push --force` sur une branche partagée.
- Aucun secret, mot de passe, clé privée ou fichier `.env` dans le dépôt.
- Activer les hooks partagés : `git config core.hooksPath .githooks`.
- Créer les branches depuis `develop` (`feature/<numéro>-<sujet>` ou `fix/<numéro>-<sujet>`), nettoyer avec `git rebase -i develop` et lier l'issue via `Closes #<numéro>`.