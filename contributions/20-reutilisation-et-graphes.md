# Quand peut-on conserver un témoin canonique ?

**Toyin Chancel Arnold Lazare WANVOEGBE** · [ORCID](https://orcid.org/0009-0002-4339-4591) · Fiche D20 · 12 décembre 2026

Critère de contrôle et expériences sur graphes orientés finis · Campagnes exp123–exp127

## Vérifier le choix d'une dérivation

On fixe un programme positif sûr à corps non vides, une base B et une coupe. La hauteur minimale se calcule en donnant le rang zéro aux sources et le coût 1 + max des rangs des prémisses à une instance de règle. À coût égal, une clé canonique de la règle et de sa substitution départage les instances. Les clés identifient les instances sans ambiguïté.

Si un témoin est déjà canonique sur B, il le reste sur toute partie de B contenant ses feuilles, à programme et ordre inchangés. Chaque sous-preuve survit et toute meilleure possibilité sur la partie aurait déjà existé sur B. Pour une preuve assemblée à partir de plusieurs coupes, l'hypothèse de départ demande elle-même un contrôle.

On peut vérifier une table de rangs entiers naturels sur un domaine fini de faits D en trois étapes.

1. Les faits de rang zéro sont exactement B.
2. Pour chaque instance dont le corps est dans D, la tête appartient à D et son rang ne dépasse pas le coût de cette instance.
3. Tout fait de rang positif possède une instance qui atteint son rang.

La deuxième condition donne une borne inférieure sur la hauteur de chaque dérivation, par induction sur l'arbre. La troisième fournit une dérivation atteignant cette borne, par descente stricte des rangs. D est donc la clôture exacte. Il suffit ensuite de vérifier, à chaque nœud, la plus petite clé parmi les instances atteignant le rang et de contrôler les enfants correspondants.

Sur 3 602 cas, la réutilisation est correcte dans 3 440 cas et la reconstruction nécessaire dans 162. Un cas conserve les feuilles mais change de hauteur. Un contrôle distinct montre que même une hauteur identique peut masquer une autre règle interne. Obtenir puis vérifier les rangs a un coût, à comparer au recalcul avant emploi.

## Coût des parcours

Pour un chemin à n sommets, on observe le départ et ses n−1 arêtes. Les règles Start(x) → Reach(x) et Reach(x) ∧ Edge(x,y) → Reach(y) propagent l'accessibilité. Les parcours suivants produisent les mêmes témoins. Un test désigne l'examen d'un candidat de prémisse.

| Parcours | Tests | Instances réussies, répétitions comprises | Tests pour n = 72 |
|---|---:|---:|---:|
| Balayage complet | n³ + 2n + 1 | n² + 2n | 373 393 |
| Index des arêtes sortantes, paliers répétés | 2n² + 2n | n² + 2n | 10 512 |
| Nouveaux sommets de chaque niveau | 2n | n | 144 |

Sur un graphe orienté, soit h la plus grande distance finie au départ augmentée de un. Dans les deux premiers parcours, chaque sommet accessible v de distance d apparaît h−d fois pendant le calcul des rangs, puis h−d−1 fois pendant le choix des témoins. Chacune de ces visites examine toutes les arêtes ou seulement celles qui sortent de v, selon le plan. Le dernier parcours traite chaque sommet accessible une fois et compare toutes les clés concurrentes du même palier avant de choisir.

Les décomptes et les arbres concordent sur 5 632 couples graphe-départ et six profils supplémentaires. Les cas exhaustifs couvrent trois sommets avec boucles possibles et tout départ, puis quatre sommets sans boucle et un départ fixé. Les formules comptent les examens de candidats. Elles excluent notamment la construction de l'index, le coût des clés et la sérialisation des arbres.

## Suspendre la lecture

Le lecteur garde en mémoire son état, ses budgets et le début de la ligne en cours. Un fragment vide laisse la lecture ouverte. Seule une fin explicite permet de valider le document. Deux vecteurs, dont un contenant un caractère UTF-8 sur deux octets, ont été vérifiés à chacune des 1 255 positions de coupure. Une expérience de bout en bout confirme 69 certificats et rejette chacun d'eux avec un mauvais numéro de couche. La reprise après arrêt du processus reste hors de cette expérience.

## Positionnement et citation

La profondeur minimale héréditaire est étudiée par [Bourgaux et al.](https://proceedings.kr.org/2022/10/kr2022-0010-bourgaux-et-al.pdf). L'[indexation en Datalog](https://www.vldb.org/pvldb/vol12/p141-subotic.pdf), le [parcours en largeur](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-fall-2011/8f89fd0ad2e9af6dbe075dd503e81d18_MIT6_006F11_lec13_orig.pdf) et l'[analyse incrémentale par fragments](https://hackage-content.haskell.org/package/attoparsec-0.12.1.2/docs/Data-Attoparsec-ByteString.html) ont des antécédents. Les formules portent sur les plans précis de cette étude. Aucune priorité générale n'est revendiquée.

Toyin Chancel Arnold Lazare WANVOEGBE (2026). *Quand peut-on conserver un témoin canonique ?* Fiche D20 de *Datalog positif typé sur ensembles finis — preuves, supports et certificats*, version 1.3.0. [Version en ligne](https://github.com/chancelwanvoegbe-arch/LAB_MATH_DATALOG/blob/main/contributions/20-reutilisation-et-graphes.md).

[Sommaire et bibliographie](../README.md) · [Métadonnées de citation](../CITATION.cff)
