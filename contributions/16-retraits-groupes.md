# Comment calculer plusieurs retraits en un seul point fixe ?

**Toyin Chancel Arnold Lazare WANVOEGBE** · Fiche D16 · 12 décembre 2026

Justification par projection et étude de coût · Campagnes exp45, exp109–exp110, exp112–exp114

On attribue une position de bit à chaque source à retirer. Le bit i d'un fait vaut un si ce fait est dérivable en l'absence de la source i. Au départ, chaque source est présente partout sauf à sa propre position. Une règle combine les prémisses par intersection des bits et les alternatives par union.

## Raisonnement

La projection sur un bit commute avec les deux opérations. Par induction sur les tours, chaque coordonnée coïncide avec une saturation séparée. Un fait retiré en tant que source peut retrouver son bit par une dérivation. Lors d'une réduction gloutonne, un candidat dispensable doit être retesté après un autre retrait.

## Résultat

Si U borne le nombre de faits accessibles et si un lot traite w retraits, deux tables de masques utilisent au plus 2Uw positions logiques. On peut limiter w et parcourir plusieurs lots. Une campagne a comparé 5 178 paquets aux sorties de référence et contrôlé leur rejeu.

## Portée

Cette borne ignore les structures du langage, les copies de modèles et la sérialisation. Elle ne limite pas la mémoire totale. Le meilleur temps dépend du volume de sortie et de la structure des règles.

## Citation de la fiche

Toyin Chancel Arnold Lazare WANVOEGBE (2026). *Comment calculer plusieurs retraits en un seul point fixe ?* Fiche D16 de *Datalog positif typé sur ensembles finis — preuves, supports et certificats*. [Version en ligne](https://github.com/chancelwanvoegbe-arch/LAB_MATH_DATALOG/blob/main/contributions/16-retraits-groupes.md).

[Sommaire, statut scientifique et bibliographie](../README.md) · [Métadonnées de citation](../CITATION.cff)
