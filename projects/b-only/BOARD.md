# Tableau de pilotage B-Only 2026

Dernière mise à jour du suivi financier : 2026-12-07
Événement : 7 au 9 novembre 2026  
Lieu : Novotel Annecy Centre

## Rôle

Ce fichier décrit la structure du portefeuille B-Only. L’état vivant des actions se trouve dans la [vue GitHub Project B-Only 2026](https://github.com/users/Alpinechain/projects/1/views/2) et dans les Issues.

Toutes les Issues du tableau portent le label `project:b-only` et sont automatiquement synchronisées dans le Project.

Les états détaillés nécessaires aux vignettes sont tenus séparément dans les
registres [`INTERVENANTS.md`](INTERVENANTS.md) et
[`ORGANISATIONS.md`](ORGANISATIONS.md). Les actions restent dans les Issues et
le champ `Statut opérationnel` du Project continue de faire foi.

## Suivi financier au 7 décembre 2026

Le bilan financier est établi et l’[issue de consolidation #26](https://github.com/Alpinechain/Alpinechain_Association/issues/26) est clôturée. Le contrôle dans Paheko a confirmé la concordance du solde Stripe et la correction Swiss Bitcoin Pay. La restitution du second virement Novotel reste en attente.

## Site B-Only · 13 décembre 2026

| Suivi | Prochaine décision |
|---|---|
| [#267 · Migration](https://github.com/Alpinechain/Alpinechain_Association/issues/267) | [Prototype Astro et Sveltia](https://github.com/Alpinechain/B-Only-Website/pull/1) en revue. Cyrille évalue le parcours et consulte Wil pour le graphisme. Consigner le verdict dans #267 avant de passer à la [mission 02](site/README.md). |
| [#45 · Accès et domaine](https://github.com/Alpinechain/Alpinechain_Association/issues/45) | Sécuriser les accès Framer et suivre séparément le transfert vers Infomaniak. Le transfert ne vaut pas autorisation de bascule. |

## Autres chantiers — repères du 16 novembre 2026

| Issue ouverte | Suite attendue |
|---|---|
| [#198](https://github.com/Alpinechain/Alpinechain_Association/issues/198) Billet groupé BWS | Confirmer la transmission du billet vendu et le reversement BWS. |
| [#27](https://github.com/Alpinechain/Alpinechain_Association/issues/27) Retours et risques | Questionnaire envoyé le 16 novembre. Synthétiser les réponses et consigner les incidents ou difficultés de l’édition. |
| [#12](https://github.com/Alpinechain/Alpinechain_Association/issues/12) Audiovisuel | Inventorier les rushs, confirmer leur sauvegarde et les droits de diffusion, puis attribuer le montage et les replays. |
| [#153](https://github.com/Alpinechain/Alpinechain_Association/issues/153) Bilan de l’édition | Consigner le déroulement et les écarts des 7 au 9 novembre, renseigner les bilans des 10 et 12 novembre et confirmer la revue du 24 ainsi que les responsables des suites. |

La logistique et les paiements Bitcoin du bar ([#25](https://github.com/Alpinechain/Alpinechain_Association/issues/25)), la communication ([#24](https://github.com/Alpinechain/Alpinechain_Association/issues/24)), Bitstack ([#4](https://github.com/Alpinechain/Alpinechain_Association/issues/4)), Neowalt ([#147](https://github.com/Alpinechain/Alpinechain_Association/issues/147)) et la commande Mill3sim3 ([#217](https://github.com/Alpinechain/Alpinechain_Association/issues/217)) sont soldés. Les codes sponsors sont échus ([#186](https://github.com/Alpinechain/Alpinechain_Association/issues/186)). Le programme de codes relais n’a pas été lancé faute de réponse des personnes sollicitées ([#61](https://github.com/Alpinechain/Alpinechain_Association/issues/61)).

## Dépendances de préparation de l’édition 2026

1. **Billetterie #2** fournit les volumes et revenus nécessaires à la logistique #25 et au budget #26.
2. **Programme #11** alimente la communication #24, l’audiovisuel #12 et l’occupation des espaces #25.
3. **Sponsors #3** alimente les recettes #26, les contreparties #24 et les stands #25.
4. **Logistique #25** et **audiovisuel #12** alimentent le registre des risques #27.
5. **Risques #27** valide les plans dégradés avant l’ouverture du 7 novembre 2026.

Une modification de la chaîne critique doit être répercutée dans toutes les Issues dépendantes.

## Vue GitHub Project active

- URL : https://github.com/users/Alpinechain/projects/1/views/2
- Nom : `B-Only 2026`
- Filtre de référence : `label:project:b-only`
- Groupement recommandé : `Statut opérationnel`
- Tri recommandé : `Priorité`, puis `Échéance` croissante
- Champs utiles : Titre, Priorité, Échéance, Assignees et Labels

### Vues secondaires utiles

- **B-Only — En attente** : `label:project:b-only label:waiting,blocked`
- **B-Only — Finances** : `label:project:b-only label:area:finance`
- **B-Only — Production** : `label:project:b-only label:area:event,area:technical`
- **B-Only — Validation Cyrille** : `label:project:b-only label:human-validation`

## Règles de pilotage

Chaque Issue pilote doit posséder :

- un responsable unique ;
- un objectif et une Definition of Done ;
- une prochaine action concrète ;
- une échéance dès qu’elle est décidée ;
- les dépendances vers les autres chantiers ;
- un lien vers les documents de référence ;
- les risques ou attentes de tiers explicitement signalés.

Les sous-actions importantes deviennent des Issues liées. Une checklist de 40 lignes sans responsable ni date n’est pas un plan, c’est un grenier.

## Trame de revue hebdomadaire en préparation

Ordre conseillé, 30 à 45 minutes :

1. billetterie et trésorerie ;
2. sponsors et décisions attendues ;
3. programme et confirmations ;
4. communication des 14 prochains jours ;
5. production, logistique et bar ;
6. risques critiques ;
7. décisions à faire valider par Cyrille ;
8. attribution des prochaines actions et dates.

## Definition of Done du tableau

Le tableau est opérationnel lorsque :

- [x] chaque chantier possède une Issue pilote ;
- [x] les Issues existantes sont reliées aux bons chantiers ;
- [x] les dépendances principales sont documentées ;
- [x] toutes les Issues portent `project:b-only` et remontent dans le Control Center ;
- [x] la vue enregistrée `B-Only 2026` est configurée dans l’interface ;
- [ ] chaque chantier possède une prochaine action datée et un responsable confirmé ;
- [ ] la revue hebdomadaire est intégrée au fonctionnement de l’équipe.
