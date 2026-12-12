# Une observation déjà dérivée peut-elle changer les dépendances ?

**Toyin Chancel Arnold Lazare WANVOEGBE** · [ORCID](https://orcid.org/0009-0002-4339-4591) · Fiche D22 · 12 décembre 2026

Programmes positifs de Horn sur domaines finis · Campagnes exp134–exp139

## Un ajout qui conserve la clôture

Considérons les règles A → I, I → J, J → I et I ∧ J → Q. Avec A pour unique observation, on dérive I, J et Q. Ajouter I comme observation laisse la clôture intacte. Pourtant, retirer A fait perdre Q avant cet ajout et le laisse établi après celui-ci. Un cache fondé uniquement sur la clôture complète manquerait cette différence.

## Mise à jour des observations indispensables

Fixons les règles, le domaine et une couche. Pour un but q déjà dérivé de B et une observation d de B, posons M_d = C(B ∖ {d}), où C désigne la clôture. Après l'ajout d'une observation a extérieure à B, d est indispensable à q exactement lorsque q est absent de C(M_d ∪ {a}).

En effet, pour toute base X, C(C(X) ∪ {a}) = C(X ∪ {a}). Une inclusion découle de X ⊆ C(X). Pour l'autre, C(X ∪ {a}) est clos et contient à la fois C(X) et a. Appliquer cette identité à chaque retrait donne le critère. La monotonie exclut l'apparition de nouveaux dominateurs pour un but déjà dérivé. Retirer a rétablit la base initiale.

Pour traiter plusieurs retraits ensemble, chaque fait porte un bit par observation retirée. Le corps d'une règle prend l'intersection des bits de ses prémisses, les règles alternatives leur union. On introduit a dans chaque coordonnée puis on propage les nouveaux bits jusqu'à stabilisation. La projection sur une coordonnée reproduit les étapes du calcul correspondant. Une conjonction exige toutes ses prémisses dans la même coordonnée, y compris si deux d'entre elles apparaissent au même tour.

## Contrôles finis

| Famille | Ajouts | Modèles de retrait comparés | Changements de dominateurs | Dont témoin inchangé |
|---|---:|---:|---:|---:|
| Conjonctions sans cycle | 3 584 | 6 144 | 669 | 306 |
| Récursion mutuelle et observations dérivables | 2 400 | 5 120 | 2 370 | 1 202 |
| Programme relationnel sur deux objets | 1 016 | 3 584 | 1 400 | 728 |

Les deux dernières colonnes comptent les comparaisons par but déjà établi. Parmi les 4 439 changements, 2 236 conservent l'arbre canonique entier. Une seconde vérification par intersection de modèles sur 64 programmes retrouve 10 240 résultats après un ajout et 768 après deux ajouts, pour les retraits initiaux. Ces résultats ne mesurent pas le coût de maintien des tables.

## Critère statique complémentaire

Pour une base uniquement extensionnelle, relever les ensembles de noms de prédicats des feuilles des dérivations possibles. Dans le pilote, tout appel interne à une composante récursive conserve exactement le tuple. Répéter un prédicat sur une branche répéterait donc le même fait, ce qui est impossible dans une preuve de rang strictement décroissant.

Le test exige au plus une feuille distincte par prédicat dans chaque dérivation retenue et refuse toute inclusion stricte entre deux ensembles de noms. Un sous-support strict qui suffirait encore fournirait une autre preuve canonique sur ce sous-support. Elle omettrait au moins un nom de prédicat et contredirait le test. Les répétitions ambiguës et les dépassements du budget d'analyse conduisent à l'abstention.

Sur 4 580 couples programme-prédicat du banc historique, les garanties passent de 2 954 à 2 997. Les 351 témoins observés pour les garanties supplémentaires passent les contrôles par retraits. L'absence de garantie ne démontre aucune redondance.

## Portée et citation

La [maintenance incrémentale de Datalog](https://www.cs.ox.ac.uk/boris.motik/pubs/hmh18optimised-maintenance.pdf), les [supports minimaux récursifs](https://arxiv.org/abs/2607.16443) et les [antichaînes en provenance](https://arxiv.org/abs/1910.07910) ont des précédents. L'étude n'établit aucune priorité scientifique. Le critère d'ajout suppose les mêmes règles effectives. Un changement de couche ou de règles demande un contrôle distinct.

Toyin Chancel Arnold Lazare WANVOEGBE (2026). *Une observation déjà dérivée peut-elle changer les dépendances ?* Fiche D22 de *Datalog positif typé sur ensembles finis — preuves, supports et certificats*, version 1.5.0. [Version en ligne](https://github.com/chancelwanvoegbe-arch/LAB_MATH_DATALOG/blob/main/contributions/22-observations-et-dependances.md).

[Sommaire et bibliographie](../README.md) · [Métadonnées de citation](../CITATION.cff)
