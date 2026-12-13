# Migration de b-only.org

Le 13 décembre 2026, Cyrille confirme le remplacement de Framer par **Astro en génération statique avec TypeScript et Sveltia CMS**. Le site doit être maintenable par l’association, éditable dans GitHub et servi sans processus Node permanent. Framer reste en production jusqu’à une bascule expressément autorisée.

## Pilotage et preuves

- [#267](https://github.com/Alpinechain/Alpinechain_Association/issues/267) conserve les décisions, validations, réserves et preuves jusqu’à la fin de la migration. Le [Control Center](https://github.com/users/Alpinechain/projects/1) en donne la vue portefeuille. Consigner toute décision prise dans le fil de travail Codex dans cette issue.
- [B-Only-Website](https://github.com/Alpinechain/B-Only-Website) contient le code et les contenus destinés à la diffusion. [PR web #1](https://github.com/Alpinechain/B-Only-Website/pull/1) en brouillon sur `feat/initial-astro-sveltia-prototype`. Conserver cette branche tant que la PR est ouverte.
- [Serveur](https://github.com/Alpinechain/Serveur) conserve la configuration privée et les procédures d’exploitation. [#45](https://github.com/Alpinechain/Alpinechain_Association/issues/45) suit les accès et le domaine.
- [Bilan initial](https://github.com/Alpinechain/Alpinechain_Association/issues/267#issuecomment-7674271292) · [commit 3135044](https://github.com/Alpinechain/B-Only-Website/commit/3135044) · [CI réussie](https://github.com/Alpinechain/B-Only-Website/actions/runs/49122728256). Les archives de 2026 restent conservées, notamment [#33](https://github.com/Alpinechain/Alpinechain_Association/issues/33) et [#229](https://github.com/Alpinechain/Alpinechain_Association/issues/229).

### Documentation technique de la version examinée

[Démarrage](https://github.com/Alpinechain/B-Only-Website/blob/3135044/README.md) · [Architecture et programme](https://github.com/Alpinechain/B-Only-Website/blob/3135044/docs/architecture.md) · [Inventaire Framer](https://github.com/Alpinechain/B-Only-Website/blob/3135044/docs/migration-framer.md) · [Édition](https://github.com/Alpinechain/B-Only-Website/blob/3135044/docs/editorial-workflow.md) · [Recette](https://github.com/Alpinechain/B-Only-Website/blob/3135044/docs/recette.md) · [Déploiement proposé](https://github.com/Alpinechain/B-Only-Website/blob/3135044/docs/deployment.md).

## Mission 02 · revue guidée

Depuis le dépôt web, lancer le prototype selon le README. Tester sur ordinateur puis sur téléphone ou en vue mobile. Documenter dans #267 la version, le parcours, le verdict et les écarts reproductibles.

| Parcours | Critère à valider |
|---|---|
| Accueil et navigation | Cyrille vérifie la lisibilité, le menu au clavier et le caractère historique de 2026. Wil compare logo, titre, trame, couleurs et composition avec Framer. |
| Programme → fiche → vidéo | Choisir le dimanche, ouvrir la fiche d’Élodie Lué puis son replay. Vérifier les deux interventions, les salles, les horaires et le retour au programme. |
| Partenaires, FAQ et informations | Vérifier les intitulés, la fermeture Pretix et l’ancre /#hebergement sans réactiver les anciennes offres. |
| Administration | Utiliser une copie de travail isolée. Modifier une FAQ, vérifier l’aperçu et le diff. Un brouillon et son image doivent rester absents du build. |

Réponse attendue par parcours dans #267 : **validé**, **à corriger** ou **non testé**, avec l’auteur du retour et la date. La revue graphique ne vaut ni validation juridique des médias ni accord de fusion.

### Conditions pour la suite

1. **Ressources.** Wil et Cyrille identifient les originaux et vérifient la licence du code, les droits des marques, portraits et polices. Pour chaque dérivé retenu, tracer source, version, titulaire, usage permis, crédit éventuel et preuve. Conserver les substitutions jusqu’à validation.
2. **Édition GitHub.** Qualifier avec accord un accès au seul dépôt web, sans relais OAuth externe non maîtrisé. Vérifier les capacités du forfait privé et les rôles. Proposer les protections avant de modifier les accès. Tester sur branche dédiée le parcours réel Sveltia → brouillon → PR → CI → revue, avec refus du push direct et sans fusion. Conserver les liens et résultats. Le test simulé de la mission 01 ne couvre pas ce parcours.
3. **Préproduction.** Après validation du prototype, préparer une PR séparée dans Serveur pour test.b-only.org. Vérifier TLS, accès authentifié, refus anonyme y compris médias, non-indexation, CSP, erreurs 404 et absence de secrets. Vérifier la capacité, les sondes et la journalisation. Aucun changement de DNS ou de serveur sans accord.
4. **Exploitation.** Sur environnement autorisé, restaurer une sauvegarde Restic en isolation et vérifier les empreintes. Déployer un artefact identifié par SHA, revenir à la version précédente et rejouer les contrôles. Consigner versions, durée, résultats et anomalies. Obtenir ensuite un accord distinct pour toute bascule. Conserver Framer et les archives jusqu’à décision explicite.

## Ressources Nextcloud

Le dossier **Site web** sous Association / Action - Initiatives / B-Only est commun aux éditions. Garder les textes de pilotage et décisions sur GitHub.

| Dossier | Destination |
|---|---|
| 01_Identite-graphique | Nouveaux fichiers maîtres et chartes |
| 02_Ressources-par-edition/2026 | Nouvelles ressources propres à l’édition |
| 03_Exports-web | Dérivés préparés pour validation |
| 04_Recette-et-captures | Captures et preuves visuelles, sans données privées |
| 05_Archives-Framer | Futurs exports contrôlés avant la bascule |

Les sources déjà classées restent en place. Deux variantes proches du logo actuel ont été repérées dans les dossiers B-Only et Website. La correspondance avec le fichier maître et la licence Zig Regular restent à établir. Pour 2026, consulter les photos et logos du programme, les vignettes, les sources du kit partenaire et les médias de l’édition. La présence d’un fichier n’autorise pas sa diffusion. Vérifier les droits d’accès avant tout dépôt sensible. Aucun lien public à créer.
