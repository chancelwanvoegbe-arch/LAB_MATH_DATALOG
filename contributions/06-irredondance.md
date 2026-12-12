# Quand toutes les feuilles du témoin sont-elles nécessaires ?

**Toyin Chancel Arnold Lazare WANVOEGBE** · Fiche D06 · 12 décembre 2026

Critères suffisants et contre-exemple · Campagnes exp17, exp21, exp25, exp28, exp31–exp34

Dans un programme non récursif à consommateur unique, chaque prédicat a au plus une occurrence dans les corps de règles. Sous les hypothèses du manuscrit, les chemins de positions des feuilles déterminent les choix nécessaires. Toute dérivation du but est alors irrédundante.

## Raisonnement

Pour une règle récursive linéaire `T(h) ← T(b) ∧ E(e)`, une condition suffisante demande que chaque variable d'état soit enregistrée dans l'étiquette E ou conserve une position passive. Les bases ont un seul atome extensionnel. Si E sert aussi de base, la base est unique et injective. La garantie vise les dérivations héréditairement de hauteur minimale.

## Résultat

Le registre à retard montre la limite. Prenons `T(x,y) ← B(x,y)` et `T(y,z) ← T(x,y) ∧ E(x,z)`, avec B(1,2) et les arcs (0,0), (1,0), (1,2), (2,1). Pour T(0,2), la suite 1,2,0,1,0,2 utilise les cinq faits au rang 5. En ôtant la boucle, la suite 1,2,2,1,1,0,2 atteint le but au rang 6. On peut vérifier les deux rangs en énumérant les états successifs.

## Portée

Le décompte corrigé des essais donne 2 954 couples programme–prédicat garantis sur 4 580. Parmi les 1 626 autres, 494 présentent une redondance observée. Une absence de contre-exemple dans les 1 132 autres cas ne vaut pas preuve.

## Citation de la fiche

Toyin Chancel Arnold Lazare WANVOEGBE (2026). *Quand toutes les feuilles du témoin sont-elles nécessaires ?* Fiche D06 de *Datalog positif typé sur ensembles finis — preuves, supports et certificats*. [Version en ligne](https://github.com/chancelwanvoegbe-arch/LAB_MATH_DATALOG/blob/main/contributions/06-irredondance.md).

[Sommaire, statut scientifique et bibliographie](../README.md) · [Métadonnées de citation](../CITATION.cff)
