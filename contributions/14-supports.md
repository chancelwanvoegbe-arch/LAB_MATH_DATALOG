# Comment certifier un support minimal par inclusion ?

**Toyin Chancel Arnold Lazare WANVOEGBE** · Fiche D14 · 12 décembre 2026

Réduction gloutonne et vérification des retraits · Campagnes exp14, exp107–exp110

Partir des feuilles distinctes du témoin initial. Essayer chaque retrait dans un ordre fixe et le conserver si le but reste dérivable. Le support final M suffit. Pour chaque fait retenu f, il faut prouver l'absence du but sur M privé de f.

## Raisonnement

Lors d'un retrait refusé, soit C le support courant et N la clôture de C privé de f. Puisque M est inclus dans C, le modèle N contient M privé de f et exclut toujours le but. Le même certificat reste valable après les suppressions suivantes. Il peut toutefois être plus volumineux que la clôture finale.

## Résultat

Dans un profil de 1 024 couples programme–base, le but est absent 368 fois. Parmi les 656 cas établis, 126 réductions du support augmentent le rang. On conserve donc le témoin initial et la nouvelle dérivation séparément.

## Portée

La réduction gloutonne par monotonie est classique. L'ordre peut conduire à plusieurs minima par inclusion. Si A suffit seul et si B et C suffisent ensemble, retirer A d'abord peut conduire à {B,C} alors que {A} est plus petit.

## Citation de la fiche

Toyin Chancel Arnold Lazare WANVOEGBE (2026). *Comment certifier un support minimal par inclusion ?* Fiche D14 de *Datalog positif typé sur ensembles finis — preuves, supports et certificats*. [Version en ligne](https://github.com/chancelwanvoegbe-arch/LAB_MATH_DATALOG/blob/main/contributions/14-supports.md).

[Sommaire, statut scientifique et bibliographie](../README.md) · [Métadonnées de citation](../CITATION.cff)
