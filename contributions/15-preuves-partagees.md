# Quelles observations appartiennent à une preuve partagée ?

**Toyin Chancel Arnold Lazare WANVOEGBE** · Fiche D15 · 12 décembre 2026

Contre-exemple et énumération finie · Campagnes exp108, exp111, exp114

Dans ce profil, les niveaux 0, 1 et 2 vont du plus favorable au moins favorable. Chaque fait est expliqué à son premier niveau. Une même observation peut appuyer plusieurs faits, et un fait peut avoir plusieurs observations. Les étapes partagées sont représentées une seule fois.

## Raisonnement

Prenons `A → I`, `I → J` et `I ∧ J ∧ B → Q`. A est disponible au niveau 0. B et une observation de I sont disponibles au niveau 1. Dans la couche 1, Q entre au rang 2. Pourtant I est déjà dérivé de A au niveau 0. Le graphe des premières preuves a pour feuilles A et B et pour hauteur 3.

## Résultat

Reconstruire toute la preuve au niveau du but donnerait I et B. Sur les 2 916 configurations de ce profil, 165 changent d'ensemble de feuilles de cette manière. Le calcul du support doit partir des feuilles du graphe validé. Même à ensemble de feuilles constant, la dérivation de suffisance peut devoir être reconstruite.

## Portée

La convention des niveaux est explicitement inversée par rapport aux seuils de force du manuscrit. Les essais utilisent des identités d'occurrences et des validités synthétiques.

## Citation de la fiche

Toyin Chancel Arnold Lazare WANVOEGBE (2026). *Quelles observations appartiennent à une preuve partagée ?* Fiche D15 de *Datalog positif typé sur ensembles finis — preuves, supports et certificats*. [Version en ligne](https://github.com/chancelwanvoegbe-arch/LAB_MATH_DATALOG/blob/main/contributions/15-preuves-partagees.md).

[Sommaire, statut scientifique et bibliographie](../README.md) · [Métadonnées de citation](../CITATION.cff)
