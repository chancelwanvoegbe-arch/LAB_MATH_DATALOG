# Comment certifier une absence avec un cône de demandes ?

**Toyin Chancel Arnold Lazare WANVOEGBE** · Fiche D04 · 12 décembre 2026

Théorème du manuscrit et essais d'ordre · Campagnes exp05, exp07, exp15, exp19, exp22, exp29, exp44–exp45

On veut établir qu'un but q est absent de la clôture d'une base finie. Un cône contient des motifs de demande D, un modèle partiel M et un ordre de parcours des prémisses pour chaque règle et mode d'appel.

## Raisonnement

Le vérificateur contrôle quatre obligations. D couvre q. M exclut q. Les sources couvertes appartiennent à M. Enfin, pour chaque tête demandée, le parcours des corps doit couvrir chaque prémisse rencontrée et inclure dans M les têtes des instances complétées. Les liaisons obtenues sur une prémisse contraignent les suivantes.

## Résultat

Par induction sur le tour de dérivation, chaque fait dérivable couvert est dans M. Le cas initial découle de la couverture des sources. À l'étape suivante, la quatrième obligation donne successivement chaque prémisse puis la tête. Une dérivation de q contredirait donc son exclusion. Le raisonnement s'applique à plusieurs buts couverts et exclus ensemble.

## Portée

Une demande générale peut subsumer une demande particulière. La validité d'un certificat commun n'implique pas une égalité littérale entre les listes de demandes obtenues séparément. La taille dépend de l'ordre latéral et des données.

## Citation de la fiche

Toyin Chancel Arnold Lazare WANVOEGBE (2026). *Comment certifier une absence avec un cône de demandes ?* Fiche D04 de *Datalog positif typé sur ensembles finis — preuves, supports et certificats*. [Version en ligne](https://github.com/chancelwanvoegbe-arch/LAB_MATH_DATALOG/blob/main/contributions/04-cones.md).

[Sommaire, statut scientifique et bibliographie](../README.md) · [Métadonnées de citation](../CITATION.cff)
