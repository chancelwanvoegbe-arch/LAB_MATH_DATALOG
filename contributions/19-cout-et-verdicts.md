# Pourquoi un certificat plus compact peut-il coûter plus de temps ?

**Toyin Chancel Arnold Lazare WANVOEGBE** · [ORCID](https://orcid.org/0009-0002-4339-4591) · Fiche D19 · 12 décembre 2026

Décompte exact pour un algorithme donné et contrôles sur flux figé · Campagnes exp120–exp122

## Le coût d'une seconde construction

Considérons n sommets en chemin orienté, un fait de départ et n−1 arêtes. Les deux règles sont Start(x) → Reach(x) et Reach(x) ∧ Edge(x,y) → Reach(y). Atteindre le dernier sommet exige toutes les sources.

Avec r sommets déjà atteints, le moteur étudié examine une source Start, r faits Reach et, pour chacun, les n−1 arêtes. Un passage fait donc 1 + nr tentatives d'appariement. Le calcul des rangs passe de r = 0 à n, contrôle de stabilité compris. La reconstruction des témoins examine ensuite r = 0 à n−1. Au total, reconstruire le témoin exige **n³ + 2n + 1** tentatives. Ce coût dépend du plan de jointure utilisé.

En retirant le départ, aucun sommet n'est atteint. En retirant l'arête de rang i, compté à partir de 1, il reste i sommets atteints et n−2 arêtes. Le lecteur essaie alors 1 + i(n−1) candidats. La somme sur les retraits vaut **n−1 + n(n−1)²/2**. Elle est commune aux deux modes d'émission.

## Expérience contrôlée

Les entrées, le contexte et le témoin initial sont préparés avant la mesure. On compare le paquet compressé, l'[émission directe](18-emission-directe.md) et la même émission en réutilisant le témoin déjà calculé sur exactement les mêmes sources et la même coupe. Ce dernier cas isole le coût de la reconstruction. Les temps médians incluent la production et le contrôle sur les six permutations des trois méthodes.

| Sources | Appariements de reconstruction | Candidats du lecteur | Paquet (ms) | Direct (ms) | Réutilisation (ms) |
|---:|---:|---:|---:|---:|---:|
| 6 | 229 | 80 | 4,396 | 4,101 | 2,808 |
| 12 | 1 753 | 737 | 16,819 | 15,626 | 10,778 |
| 24 | 13 873 | 6 371 | 69,381 | 78,960 | 44,001 |
| 36 | 46 729 | 22 085 | 168,369 | 242,932 | 116,163 |

Les empreintes et les rapports concordent. Le calcul répété explique une part du ralentissement observé sur les deux plus grands chemins. L'égalité des feuilles d'une preuve partagée entre plusieurs niveaux ne suffit pas à justifier cette réutilisation. Ces durées locales ne prédisent pas celles d'un moteur indexé.

## Lecture indépendante

Un flux de 685 octets décrit les règles A → I, B → J et I ∧ J ∧ C → Q sur un même objet. Les retraits de A, B et C donnent respectivement les modèles {B,C,J}, {A,C,I} et {A,B,I,J}. Chaque modèle est clos et exclut Q. Les trois modèles totalisent dix occurrences et sept tentatives de jointure.

Sur 1 080 combinaisons de budgets, le lecteur retrouve tous les résultats calculés à la main. Une seconde série de 714 cas comprend les 685 préfixes stricts, des erreurs simultanées et des interruptions. Les six exécutions isolées rendent des rapports identiques. Une fin définitive prématurée invalide le flux. Une lecture en attente laisse le contrôle sans conclusion. Le déterminisme observé concerne les mêmes octets, limites, règles ordonnées et signaux de lecture.

## Travaux voisins et citation

[Calautti et al.](https://doi.org/10.1145/3695829) étudient les témoins minimaux par inclusion. [Tantow et al.](https://doi.org/10.4230/LIPIcs.ITP.2025.36) vérifient des preuves et des modèles Datalog. [Lammich](https://doi.org/10.1007/978-3-031-63498-7_26) traite de lecture progressive dans un autre formalisme. Ces précédents limitent la portée d'une éventuelle revendication d'originalité. Cette fiche rapporte des mesures et deux décomptes propres au pilote.

Toyin Chancel Arnold Lazare WANVOEGBE (2026). *Pourquoi un certificat plus compact peut-il coûter plus de temps ?* Fiche D19 de *Datalog positif typé sur ensembles finis — preuves, supports et certificats*, version 1.2.0. [Version en ligne](https://github.com/chancelwanvoegbe-arch/LAB_MATH_DATALOG/blob/main/contributions/19-cout-et-verdicts.md).

[Sommaire et bibliographie](../README.md) · [Métadonnées de citation](../CITATION.cff)
