# Existe-t-il un support minimal qui conserve le rang optimal ?

**Toyin Chancel Arnold Lazare WANVOEGBE** · Fiche D07 · 12 décembre 2026

Question de complexité et réduction à examiner · Campagnes exp17, exp21, exp25, exp34

Soient P un programme positif fixé, S une base finie et q un but dérivable. On cherche une partie M de S qui soit minimale par inclusion pour q et qui conserve le rang de q dans S. Cela demande simultanément la suffisance, la nécessité de chaque fait de M et l'égalité des deux rangs.

## Raisonnement

La vérification d'un candidat est polynomiale en taille de données pour un programme Datalog fixé. Calculer les rangs sur S et M puis refaire la saturation sur chaque retrait unitaire de M. La monotonie permet de conclure sur toutes les parties strictes à partir des seuls retraits unitaires.

## Résultat

Pour `A ∧ B → Q`, `A → I` et `I → Q`, la base {A,B} donne Q au rang 1. Seul {A} est minimal par inclusion et donne Q au rang 2. Ce cas sépare le problème d'existence de la simple reconnaissance d'un support fourni.

## Portée

Le laboratoire a étudié une réduction et des contrôles finis. La lecture des résultats voisins, notamment ceux sur WhyMinimal, reste à compléter avant de revendiquer une priorité. Cette fiche ne revendique aucune nouveauté en complexité.

## Citation de la fiche

Toyin Chancel Arnold Lazare WANVOEGBE (2026). *Existe-t-il un support minimal qui conserve le rang optimal ?* Fiche D07 de *Datalog positif typé sur ensembles finis — preuves, supports et certificats*. [Version en ligne](https://github.com/chancelwanvoegbe-arch/LAB_MATH_DATALOG/blob/main/contributions/07-rang-optimal.md).

[Sommaire, statut scientifique et bibliographie](../README.md) · [Métadonnées de citation](../CITATION.cff)
