# Que conserve une représentation par graphe ?

**Toyin Chancel Arnold Lazare WANVOEGBE** · Fiche D02 · 12 décembre 2026

Étude expérimentale · Campagnes exp06–exp08, exp10, exp38–exp45

Pour la règle `A ∧ B → C`, deux arcs indépendants vers C donneraient à tort l'impression que A suffit. Dans le graphe d'incidence, un sommet représente l'instance de règle et exige toutes ses prémisses. Plusieurs instances concluant C offrent autant d'alternatives.

## Raisonnement

Au départ, marquer les faits sources au rang zéro. Une instance active donne à sa tête le rang 1 plus le plus grand rang de ses prémisses. Retenir le plus petit rang disponible pour chaque tête. Un cycle sans source reste inactif. Cette construction est contrôlable par comparaison avec les tours de saturation.

## Résultat

Les campagnes comparent des représentations d'incidence, des circuits partagés et des projections sur des graphes synthétiques finis. Elles examinent aussi la factorisation de sommets, les interfaces entre sous-graphes et la déduplication des instances à la frontière de chaque tour.

## Portée

Une projection pour la visualisation peut oublier des prémisses ou des alternatives. Une image de chemin ne certifie donc ni sa suffisance ni l'absence d'autres preuves.

## Citation de la fiche

Toyin Chancel Arnold Lazare WANVOEGBE (2026). *Que conserve une représentation par graphe ?* Fiche D02 de *Datalog positif typé sur ensembles finis — preuves, supports et certificats*. [Version en ligne](https://github.com/chancelwanvoegbe-arch/LAB_MATH_DATALOG/blob/main/contributions/02-graphes.md).

[Sommaire, statut scientifique et bibliographie](../README.md) · [Métadonnées de citation](../CITATION.cff)
