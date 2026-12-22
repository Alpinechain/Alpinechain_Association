# AlpineChain — Maintenant

Mise à jour du **22 décembre 2026** · [Revue W52](https://github.com/Alpinechain/Alpinechain_Association/issues/273)

Cyrille valide le bilan de la semaine.

## D’ici au 12 janvier 2027

Aucun début d’événement dans la billetterie ni jalon GitHub ouvert aux horizons du 5 et du 12 janvier. Le parcours d’adhésion reste accessible. Confirmer les dates encore hors calendrier avant toute annonce.

| Sujet | Prochaine vérification | Suivi |
|---|---|---|
| Billetterie | La restauration et les lectures via le connecteur ont réussi. Vérifier les anciens liens, les accès restants, les notifications de paiement, la réception des courriels et la connexion administrateur avant le prochain événement. | [Recette privée](https://github.com/Alpinechain/Serveur/issues/215) |
| B-Only 2026 | Localiser les rushs et leur seconde copie. Attribuer les risques et les solutions de repli. | [Captation](https://github.com/Alpinechain/Alpinechain_Association/issues/12) · [Continuité](https://github.com/Alpinechain/Alpinechain_Association/issues/27) |
| B-Only 2027 | Le [site](https://b-only.org/) est en service. Compléter le retour d’expérience et arbitrer le lieu et la date. | [Site](https://github.com/Alpinechain/Alpinechain_Association/issues/267) · [Préparation 2027](https://github.com/Alpinechain/Alpinechain_Association/issues/258) |
| Association | Relever la prochaine échéance d’assurance et préciser la répartition des travaux de l’AG. | [Assurance](https://github.com/Alpinechain/Alpinechain_Association/issues/132) · [AG 2027](https://github.com/Alpinechain/Alpinechain_Association/issues/259) |

## Exploitation du 22 décembre

Les 14 points d’entrée vérifiés répondent en HTTPS. Aucun incident public ouvert. La [billetterie](https://ticket.alpinechain.xyz/) et les deux boutiques ont été mises à jour. La vérification des anciens liens de billetterie reste ouverte. Les preuves techniques sont consignées dans le [suivi privé de décembre](https://github.com/Alpinechain/Serveur/issues/209).

## Historique — point du 13 décembre

La billetterie a été transférée vers [ticket.alpinechain.xyz](https://ticket.alpinechain.xyz/). Les contrôles avant et après conversion concordent sur 8 événements, 419 commandes, 528 enregistrements de paiement et 8 factures. La restauration isolée de l’export source a réussi. Le test d’une sauvegarde de la nouvelle cible, les accès et les redirections restent suivis dans [Serveur #215](https://github.com/Alpinechain/Serveur/issues/215). L’intégration de Sattle sera étudiée séparément.

L’accueil 2027 et les archives 2026 ont été publiés dans deux projets Framer distincts. La migration vers la nouvelle interface reste en cours dans [#267](https://github.com/Alpinechain/Alpinechain_Association/issues/267).

[Suivi de la revue d’exploitation #264](https://github.com/Alpinechain/Alpinechain_Association/issues/264)

## Historique — point du 7 décembre

- **Comptabilité.** Les rapprochements mensuels d’octobre et novembre sont clôturés dans GitHub. Le solde Stripe de fin novembre concorde avec le relevé et la correction Swiss Bitcoin Pay figure dans Paheko. La restitution du second virement Novotel reste en attente. [Suivi financier B-Only #26](https://github.com/Alpinechain/Alpinechain_Association/issues/26)
- **Continuité.** Contrôle Restic réussi sur les métadonnées et 5 % des packs. La restauration isolée de Paheko a été validée par un contrôle d’intégrité et une lecture authentifiée du journal.
- **Pretix externe.** Vérification de la sauvegarde source mise en attente. La preuve de sauvegarde et de restauration de l’instance externe reste un prérequis à la bascule.

## Historique — revue d’exploitation W48 du 23 novembre

- **Services.** À 20 h 37 (Paris), les dix points d’entrée publics répondaient HTTP 200. Le [dernier run du moniteur](https://github.com/Alpinechain/Alpinechain_Association/actions/runs/45181086404) a réussi. Aucun incident de services publics ouvert dans le dépôt Association.
- **Sauvegarde.** Sauvegarde terminée à 03 h 26 (Paris), snapshot relu sur le dépôt Restic distant. Le dernier contrôle des métadonnées et de 5 % des packs a réussi le 22 novembre. Dernière restauration isolée documentée le 16 novembre pour le bar. La preuve de restauration de Pretix externe reste attendue. [Serveur #153](https://github.com/Alpinechain/Serveur/issues/153)
- **Capacité et maintenance.** Racine à 51 %, volume Podman à 63 % (94 Gio libres), 28 conteneurs actifs dont 14 déclarés sains, deux tâches terminées avec code 0. Stack active. Prochaine vérification Restic le 29 novembre et prochain contrôle mensuel le 6 décembre. Les erreurs applicatives relevées dans le journal de sauvegarde sont à qualifier avec les écarts de production déjà suivis. Le gel Pretix reste en vigueur dans l’attente de la validation SBP. [Serveur #152](https://github.com/Alpinechain/Serveur/issues/152)
- **Bilan du 24 novembre.** La billetterie publique B-Only indique que les réservations sont terminées. Cyrille coordonne les suites financières, le reversement BWS, les risques et les replays dans [l’index du bilan #153](https://github.com/Alpinechain/Alpinechain_Association/issues/153). La revue du Control Center est clôturée et ses suites restent suivies dans les issues métier. [Revue #256](https://github.com/Alpinechain/Alpinechain_Association/issues/256)
- **Historique.** [Compte rendu W48 #255](https://github.com/Alpinechain/Alpinechain_Association/issues/255) · [W47 #253](https://github.com/Alpinechain/Alpinechain_Association/issues/253) · [W46 #251](https://github.com/Alpinechain/Alpinechain_Association/issues/251).

## Repères historiques — priorités avant l’ouverture

| Priorité | Résultat attendu | Source de suivi |
|---|---|---|
| Essais et régie | Jonathan et Cedric : point avec le responsable technique **mercredi 4 novembre à 11 h** ; consigner les conclusions et essais restant à effectuer | [#12](https://github.com/Alpinechain/Alpinechain_Association/issues/12) |
| Logistique | Répartir les rôles avec les bénévoles **mercredi 4 novembre à 19 h** ; mise en place **vendredi 6 au soir et samedi 7 au matin** | [#25](https://github.com/Alpinechain/Alpinechain_Association/issues/25), #12 |
| Risques | Lister et vérifier les risques **mercredi 4 novembre au soir** ; consigner responsables, plans de repli et fiche de continuité | [#27](https://github.com/Alpinechain/Alpinechain_Association/issues/27) |
| Partenaires et finances | Wallets Neowalt reçus et OK ; finaliser les contreparties Bitstack, rapprochements et engagements restants. Un ticket BWS et un Mill3sim3 vendus, confirmations du 2 novembre | #4, #147, #26, #198, #217 |
| Communication | Toutes les publications évoquées à la revue sont faites selon Cyrille le 2 novembre ; archiver les URLs et métriques manquantes | [#24](https://github.com/Alpinechain/Alpinechain_Association/issues/24) |

Les rendez-vous du **4 novembre à 11 h et 19 h** et la mise en place des **6–7 novembre** sont confirmés comme prévus par Cyrille le 2 novembre ; leur réalisation et les résultats des essais ne sont pas encore attestés. [#153](https://github.com/Alpinechain/Alpinechain_Association/issues/153) est l’index des jalons ; les détails actualisés restent dans les issues métiers.

## Décisions et suivi des 1er et 2 novembre

- **Clôturées sur décision de Cyrille :** W43 #227, W44 #232, vignettes #53, campagne Thomas #188, relais #168, campagne Loïc #203, campagne Frédéric #204 et hébergement #229. Les compléments de diffusion et d’archivage des quatre dernières sont repris dans **#24** ; leur clôture ne prouve pas une diffusion complète.
- **PR #220 clôturée sans fusion.** Les vidéos Neowalt sont reçues depuis le 19 octobre ; les lots, montages et essais restent distincts dans #147 / #12 / #25.
- **#223 clôturée après intégration des trois lots ; #153 reste l’index opérationnel.** PR #226 fusionnée (`9098fc4`), #197 fusionnée (`82b66c1`), #218 fusionnée (`e703bc1`) sur autorisation de Cyrille. Les sources Mill3sim3 sont archivées, sans nouvelle publication.
- **Codes sponsors #186 :** correction effectuée par Cyrille le 2 novembre après le blocage constaté en revue W45 : les trois codes ciblent désormais le **billet Late**, à **150 €**, pour **30 utilisations chacun**, jusqu’au **6 novembre à 23:59:59 Europe/Paris**. Paramètres API et parcours publics recontrôlés ; transmission aux sponsors et utilisations restent distinctes.
- **Revue d’exploitation W45 #246 réalisée le 2 novembre** ; cases et compte rendu actualisés dans l’issue. Les suites techniques demeurent dans Serveur #152/#153/#154 et les issues métiers.

## B-Only — repères confirmés et datés

### Programme, régie et partenaires

- Programme complet publié par #202 le 12 octobre : **30 créneaux actifs publics**, une entrée annulée conservée pour audit ; clôture lundi 11 h–11 h 50 sans invité nommé. Référence : [programme](../projects/b-only/programme/). Les besoins pratiques et autorisations restent distincts de la validation de la grille.
- Visite Novotel réalisée le 19 octobre. Implantation et mobilier à terminer dans #25 ; devis Aravision signé et envoyé, devis Grifartaix signé selon les confirmations déjà consignées. Aucun nouvel engagement ni audit financier déduit.
- **Affichage dynamique livré et mis en service** : évolutions du hall documentées les 27 et 29 octobre ; zones des salles déployées et vérifiées le **1er novembre** dans #244. [Recette détaillée](../projects/b-only/signage/RECETTE.md). Les contrôles logiciels ne remplacent pas la réception des téléviseurs, du réseau et des solutions de secours sur place (#12).
- Neowalt : **wallets bien reçus, tout est OK**, confirmation de Cyrille du 2 novembre. Les six lots documentés sont deux packs Tangem de deux cartes, deux Ellipal Titan Mini et deux SafePal X1. Aucune présence physique prévue. Deux [vidéos sources](https://github.com/Alpinechain/Alpinechain_Association/issues/147) classées dans Nextcloud le 19 octobre ; réception des wallets confirmée, essais vidéo et écrans distincts dans #12/#25.
- Statuts financiers historiques : Paymium 2 500 €, Cercle du Coin 2 000 € et Bitstack 2 000 € déclarés payés et rapprochés dans les sources existantes ; aucun nouveau contrôle de ces règlements ici. BWS : transmission des billets et reversement suivis dans #198. Bons Mill3sim3 : contrôles PDF/scan et exécution suivis dans #217, fin de vente documentée au 31 octobre.
- **Volumes confirmés par Cyrille le 2 novembre : un seul ticket BWS vendu et un seul ticket Mill3sim3 vendu.** Ne pas les additionner aux positions déjà comptées dans le relevé Pretix ci-dessous ; transmission/reversement BWS, recette et utilisation du bon Mill3sim3 restent distincts.

### Billetterie — dernier relevé disponible, pas un compteur actuel

Lecture Pretix du **2 novembre vers 20 h 53 Europe/Paris**, documentée dans #246 : **60 commandes payées**, **66 positions à prix positif** (34 Early, 23 pass standard, un Late, quatre journées samedi, deux journées dimanche, un complément BWS et une offre Mill3sim3), **trois invitations** et **un bon d’achat sans admission** comptés séparément. Ce relevé remplace celui du 26 octobre : +8 commandes payées et +10 positions à prix positif. Les positions ne représentent pas des personnes uniques ; le complément BWS reste distinct d’une nouvelle admission.

Early désactivé ; vente du pass standard terminée le 31 octobre ; **Late à 210 €** depuis le 1er novembre. Cyrille confirme le 2 novembre la correction de la présentation à 210 € et le rattachement des codes sponsors au Late ; contrôles API et publics après correction consignés dans #186/#246. Aucun achat ni paiement de test effectué.

### Communication — un suivi dans #24

- **PUBLIÉ — confirmation de Cyrille du 2 novembre : « toutes les publications ont été faites ».** Cette confirmation remplace les anciennes attentes de diffusion des publications évoquées en revue (rappels, informations pratiques/hébergement, Cercle du Coin, Blog Florent et suivi des campagnes). Dates/heures exactes par canal, URLs et métriques non fournies restent à archiver ; aucune preuve supposée n’est ajoutée. Les captations et restitutions futures de l’événement ne sont pas déclarées réalisées.
- Campagnes Nicolas, Laure, Alexandre, Marius, Thomas, Taz, Lionel et Mill3sim3 : preuves déjà archivées ; aucune reprogrammation des anciennes fenêtres. [Registre des liens](../projects/b-only/SUIVI_LIENS_PUBLICATIONS.md), [planning actif](../projects/b-only/PLANNING_PUBLICATIONS_2026-08-17_2026-11-06-v8.md).
- Loïc : Blog publié et archivé, cinq URLs sociales hors Nostr à collecter. Frédéric : six URLs hors Nostr à collecter. Diffusion confirmée globalement par Cyrille le 2 novembre ; les dates proposées ne prouvent pas les heures réelles. Suivi d’archivage dans #24.
- Hébergement : rubrique et FAQ publiées/testées le 22 octobre ; page/ancre recontrôlées le 1er novembre. **CTA unique : https://b-only.org/#hebergement**. Publication déclarée faite par Cyrille le 2 novembre ; URLs sociales à archiver dans #24.
- Blog Florent : publication confirmée dans la déclaration globale du 2 novembre ; URL à archiver. Compléments de métriques séparés. Relevé du 19 octobre : 39 observations sociales ; aucun nouveau relevé aujourd’hui.
- Nostr hors suivi, archives conservées. Piste « raisons concrètes de venir » à approfondir. **Audit du parcours de suivi, nouvelles sollicitations des relais et suivi hebdomadaire laissés de côté pour le moment**, décision du 19 octobre.

## Continuité — contrôles W45 du 2 novembre

- **W45 #246 :** dix points d’entrée publics HTTP 200, **28 conteneurs actifs, 14 healthchecks sains** ; deux anciens conteneurs de préparation terminés avec code 0. Disque `/` **51 %**, `/opt/podman` **60 %**. Sauvegarde du 2 novembre terminée à **03:48:46 Europe/Paris**, snapshot `f96e4047`, dépôt distant accessible. Dernier contrôle Restic : **1er novembre à 06:23:45**, métadonnées et 5 % des données sans erreur. Dernière restauration isolée documentée : **Pretix local, 19 octobre**, sans couverture de `join.alpinechain.xyz`.
- Office : recette DOCX, DOTX, ODT et ODS réussie le 26 octobre ; **Serveur #167 clôturée**, selon W44. Les premiers constats OnlyOffice sont historiques. Limites de recherche de compromission conservées dans le dépôt privé.
- MFA administrateurs Nextcloud imposée ; contrôle individuel du 2 novembre : **deux comptes sur quatre avec TOTP actif**, deux sans MFA activée ; un compte TOTP sans codes de secours activés. Inscriptions/recettes restantes, sauvegarde Pretix externe, confirmations fournisseurs et expirations de jetons suivies dans **Serveur #153/#154**. Douze certificats valides, aucun à moins de 30 jours ; scan Git depuis le 26 octobre sans détection sur le périmètre examiné.
- Maintenance générale après le 9 novembre dans **Serveur #152**, hors urgence validée ; Pretix et dépendances gelés. Bascule de la billetterie externe après B-Only selon **Serveur #66**.
- **Jetons — décision de Cyrille du 2 novembre :** aucune alerte d’expiration reçue ; mises à jour et renouvellement des jetons prévus **après B-Only**, après le 9 novembre. Coordination : Cyrille ; date précise, inventaire et périmètre à préparer dans **Serveur #152/#153**. Les échéances non exposées restent non vérifiées ; aucun renouvellement exécuté aujourd’hui.
- **DNS, administrateurs et droits — confirmation de Cyrille du 2 novembre :** aucun changement effectué ou autorisé de son côté depuis le 26 octobre. Cette confirmation complète les contrôles accessibles, sans remplacer l’historique exhaustif des fournisseurs. Suivi dans **Serveur #153**.
- **Contrôle mensuel dépanné le 2 novembre à 21:03:35 Europe/Paris** : permissions des métadonnées Git rétablies pour `almalinux`, fetch et service `--check` réussis. Inventaire produit sur le compose déployé ; aucun déploiement ni changement d’image. Le retard du checkout sur `origin/main` reste distinct de la réussite du diagnostic. Détails et rapport dans **Serveur #152**.
- **Control Center rétabli :** après l’erreur GraphQL du run du 2 novembre à 17:56, la réconciliation complète [41515547299](https://github.com/Alpinechain/Alpinechain_Association/actions/runs/41515547299) a terminé en **succès**. Relecture : **18 éléments ouverts, #246 présente une seule fois**, sans doublon d’issue ouverte ni page supplémentaire. Aucun changement de priorité ou de responsable inventé.

## Autres activités — repères conservés

- Souveraineté 3.0 / BitVault : rencontre du 24 septembre capitalisée, #7 clôturée le 4 octobre ; aucun prochain rendez-vous confirmé.
- Meetup Annecy Bitcoin Tour du 7 octobre réalisé, bilan dans #225. **8 commerçants actuellement au 19 octobre**, confirmation directe de Cyrille ; aucune déduction de neuf actifs depuis l’annonce CIAO ni audit des paiements.
- Repères communautaires déclarés en septembre : 8–15 participants habituels, cœur de 6–8, environ 4–6 nouveaux depuis le début de l’année ; trois adhésions individuelles 2026, environ 25 € de recettes par meetup et 100 € cumulés de goodies. Ces repères ne sont pas actualisés par cette passe. Revue stratégique : [note du 20 septembre](../notes/2026-09-20-revue-strategique-objectifs-2026.md).
- Assurance #132, confirmation documentaire SBP #193, adhésions #173, codes relais #61, migration du site #45 et bilan Meetup #225 restent dans leurs suivis propres ; aucune clôture ni nouvelle activation déduite.

## Calendrier de référence B-Only

| Date | Jalon / suivi |
|---|---|
| 2 novembre | Revue W45 réalisée (#246) ; confirmations des rendez-vous, réception Neowalt et ventes BWS/Mill3sim3 consignées |
| 4 novembre | **11 h :** Jonathan et Cedric avec le responsable technique (#12). **19 h :** bénévoles, répartition des rôles (#25). **Soir :** lister et vérifier les risques (#27), heure propre non précisée |
| 6 novembre au soir | Fin prolongée des codes Paymium/Cercle du Coin/Bitstack (#186) ; offre BWS selon #198 ; contrôle final matériel et organisation (#153) |
| 6 novembre au soir et 7 novembre au matin | Mise en place ; essais régie/écrans, accueil et secours à consigner (#12/#25/#27). Réception des wallets Neowalt déjà confirmée (#147) |
| 7–9 novembre | B-Only 2026 ; tracer incidents, décisions et écarts |
| 10, 12 et 24 novembre | Consolidation, capitalisation puis bilan financier/opérationnel intermédiaire (#153/#26) |

## Portée de la revue W45

Revue W45 du 2 novembre : contrôles GitHub, serveur et Pretix, puis vérification des corrections de billetterie effectuées par Cyrille et dépannage des automatisations demandé par lui. Les chiffres restent datés ; aucun nouvel audit comptable Paheko/Dolibarr ni des originaux Nextcloud. Aucun changement de programme, publication sociale, migration Pretix ou DNS dans ce lot. Les mises à jour documentaires restent soumises à la fusion humaine de leur PR.
