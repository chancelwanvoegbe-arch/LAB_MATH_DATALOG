# Datalog positif typé sur ensembles finis — preuves, supports et certificats

**Toyin Chancel Arnold Lazare WANVOEGBE** · [ORCID 0009-0002-4339-4591](https://orcid.org/0009-0002-4339-4591)

Notes de recherche · Édition du 12 décembre 2026 · Version 1.5.0

Une preuve courte utilise-t-elle forcément le moins de faits possible ? Une réponse négative tient en trois règles.

```text
A ∧ B → Q
A → I
I → Q
```

Avec A et B, Q est établi au premier tour. En retirant B, on peut encore prouver Q en deux tours. Ce petit exemple sépare deux objectifs de la recherche, réduire la hauteur d'une preuve et identifier les sources réellement nécessaires.

Ce recueil étudie aussi la vérification des absences, les graphes de dérivation et les calculs qu'on peut conserver après une mise à jour. Toutes les constructions portent sur des ensembles finis.

## Parcours de lecture

- Pour commencer par un contre-exemple, lire [le registre à retard](contributions/06-irredondance.md).
- Pour vérifier une conclusion, consulter [les supports minimaux](contributions/14-supports.md) et [le rejeu progressif](contributions/17-rejeu-progressif.md).
- Pour étudier une absence, lire [les cônes de demandes](contributions/04-cones.md).
- Pour suivre les mises à jour, examiner [les quatre états d'une transition](contributions/08-mises-a-jour.md).

## Catalogue des contributions et études

| Réf. | Question | Campagnes |
|---|---|---|
| D01 | [Quelle information conserver pendant la saturation ?](contributions/01-fondements.md) | exp01–exp05, exp09–exp13 |
| D02 | [Que conserve une représentation par graphe ?](contributions/02-graphes.md) | exp06–exp08, exp10, exp38–exp45 |
| D03 | [Comment distinguer support, coupe et dominateur ?](contributions/03-coupes.md) | exp04, exp06–exp07, exp14, exp18, exp23, exp26–exp27, exp45 |
| D04 | [Comment certifier une absence avec un cône de demandes ?](contributions/04-cones.md) | exp05, exp07, exp15, exp19, exp22, exp29, exp44–exp45 |
| D05 | [Quand une réduction conserve-t-elle le témoin canonique ?](contributions/05-noyaux.md) | exp03, exp12, exp16, exp20, exp24, exp34 |
| D06 | [Quand toutes les feuilles du témoin sont-elles nécessaires ?](contributions/06-irredondance.md) | exp17, exp21, exp25, exp28, exp31–exp34 |
| D07 | [Existe-t-il un support minimal qui conserve le rang optimal ?](contributions/07-rang-optimal.md) | exp17, exp21, exp25, exp34 |
| D08 | [Quand peut-on conserver une preuve après une mise à jour ?](contributions/08-mises-a-jour.md) | exp30, exp35–exp37, exp54–exp56, exp96–exp98, exp101, exp105 |
| D09 | [Pourquoi séparer cohérence atomique et inférence positive ?](contributions/09-regles.md) | exp46–exp53 |
| D10 | [Comment réparer un certificat après un changement de sources ?](contributions/10-reparation.md) | exp55–exp62, exp64–exp71 |
| D11 | [Quand commencer une jointure par la tête de règle ?](contributions/11-jointures.md) | exp59, exp63–exp77 |
| D12 | [Que doit conserver une différence entre deux instantanés ?](contributions/12-instantanes.md) | exp27, exp78–exp91 |
| D13 | [Comment contrôler ensemble plusieurs preuves et plusieurs absences ?](contributions/13-certificats.md) | exp92–exp100, exp102–exp104, exp106 |
| D14 | [Comment certifier un support minimal par inclusion ?](contributions/14-supports.md) | exp14, exp107–exp110 |
| D15 | [Quelles observations appartiennent à une preuve partagée ?](contributions/15-preuves-partagees.md) | exp108, exp111, exp114 |
| D16 | [Comment calculer plusieurs retraits en un seul point fixe ?](contributions/16-retraits-groupes.md) | exp45, exp109–exp110, exp112–exp114 |
| D17 | [Peut-on vérifier un certificat sans charger tous les modèles ?](contributions/17-rejeu-progressif.md) | exp107, exp110, exp112, exp115–exp116 |
| D18 | [Peut-on émettre et vérifier les modèles de retrait un à un ?](contributions/18-emission-directe.md) | exp117–exp119 |
| D19 | [Pourquoi un certificat plus compact peut-il coûter plus de temps ?](contributions/19-cout-et-verdicts.md) | exp120–exp122 |
| D20 | [Quand peut-on conserver un témoin canonique ?](contributions/20-reutilisation-et-graphes.md) | exp123–exp127 |
| D21 | [Un témoin inchangé garantit-il les mêmes dominateurs ?](contributions/21-stabilite-dominateurs.md) | exp128–exp133 |
| D22 | [Une observation déjà dérivée peut-elle changer les dépendances ?](contributions/22-observations-et-dependances.md) | exp134–exp139 |

## Statut scientifique

Le manuscrit associé est *Supports minimaux, cônes de demande et noyaux ordonnés pour le Datalog positif typé gradué : certificats vérifiables et témoins canoniques*, version de travail du 11 décembre 2026. Le recueil présente aussi des expériences ultérieures. Les fiches donnent des arguments et des exemples. Le manuscrit complet et les programmes expérimentaux restent hors de cette édition documentaire.

Les identifiants exp01 à exp139 servent au repérage des campagnes. Certaines études alimentent plusieurs fiches. Les énoncés signalés comme théorèmes du manuscrit relèvent de la version de travail. Les tests finis ne suffisent pas à établir un théorème général. Les références ci-dessous indiquent des antécédents et des cadres connus. Aucune priorité scientifique globale ni évaluation par les pairs n'est revendiquée.

## Comment citer

Si vous reprenez une définition propre à ces travaux, un argument, un contre-exemple ou un résultat expérimental, merci de citer la fiche concernée avec son identifiant et sa version. Pour retrouver la révision exacte sur GitHub, ouvrir la fiche, appuyer sur la touche `y` et copier le lien permanent. Citer également les sources originales des résultats classiques utilisés.

> [Toyin Chancel Arnold Lazare WANVOEGBE](https://orcid.org/0009-0002-4339-4591) (2026). *Datalog positif typé sur ensembles finis — preuves, supports et certificats*. Notes de recherche, version 1.5.0. [Dépôt GitHub](https://github.com/chancelwanvoegbe-arch/LAB_MATH_DATALOG).

Les [métadonnées de citation](CITATION.cff) indiquent la référence du recueil. Pour un article paru ultérieurement, utiliser ses propres références bibliographiques.

## Repères bibliographiques

- [Abiteboul, Hull et Vianu, Foundations of Databases](https://webdam.inria.fr/Alice/) pour la sémantique des bases déductives.
- [Green, Karvounarakis et Tannen, Provenance Semirings](https://web.cs.ucdavis.edu/~green/papers/pods07.pdf) pour les annotations de provenance.
- [Bourgaux et al., Revisiting Semiring Provenance for Datalog](https://proceedings.kr.org/2022/10/kr2022-0010-bourgaux-et-al.pdf) pour la profondeur minimale et sa variante héréditaire.
- [Calautti et al., Below and Above Why-Provenance for Datalog Queries](https://air.unimi.it/handle/2434/1157382) pour les notions voisines de support.
- [Marques-Silva, Janota et Belov, Minimal Sets over Monotone Predicates](https://sat.inesc-id.pt/~mikolas/cav13.pdf) pour la minimalité par inclusion.
- [Deutch et al., Circuits for Datalog Provenance](https://openproceedings.org/2014/conf/icdt/DeutchMRT14.pdf) pour la représentation par circuits.
- [Roy et al., Efficient and Extensible Algorithms for Multi Query Optimization](https://arxiv.org/abs/cs/9910021) pour le partage de calculs entre requêtes.
- [RFC 8785, JSON Canonicalization Scheme](https://www.rfc-editor.org/rfc/rfc8785) pour la représentation canonique des objets JSON.
