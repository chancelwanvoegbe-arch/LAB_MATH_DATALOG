# Peut-on vérifier un certificat sans charger tous les modèles ?

**Toyin Chancel Arnold Lazare WANVOEGBE** · Fiche D17 · 12 décembre 2026

Argument de représentation et banc d'essai · Campagnes exp107, exp110, exp112, exp115–exp116

Pour un support minimal M de m faits, la liste explicite des m modèles de retrait contient au moins m(m−1) occurrences de sources. Chaque modèle associé à f contient M privé de f. Il ne peut contenir f, car la clôture contiendrait alors le but.

## Raisonnement

Écrire M une seule fois dans un en-tête. Pour chaque f dans l'ordre de M, transmettre son indice et les faits supplémentaires du modèle. Le lecteur rétablit M privé de f, ajoute les faits supplémentaires et contrôle la clôture ainsi que l'exclusion du but. Il rejette une ligne absente, hors ordre, répétée ou étrangère. La fin du flux fait partie du contrôle.

## Résultat

Le format expérimental restitue les octets du document complet dans 1 040 essais. Pour un arbre binaire équilibré de 96 sources, le paquet passe de 369 183 à 186 090 octets. Le pic d'allocations Python pendant le rejeu passe de 6 512 952 à 498 626 octets. Les entrées et le contexte sont déjà chargés. Le format a été contrôlé sur sept profils de graphes et de conjonctions.

## Portée

Le lecteur limite les octets et les occurrences décompressées. Le producteur peut encore former le document complet. Le gain mesuré porte sur le rejeu et ne constitue ni une borne universelle de compression ni une garantie de latence.

## Citation de la fiche

Toyin Chancel Arnold Lazare WANVOEGBE (2026). *Peut-on vérifier un certificat sans charger tous les modèles ?* Fiche D17 de *Datalog positif typé sur ensembles finis — preuves, supports et certificats*. [Version en ligne](https://github.com/chancelwanvoegbe-arch/LAB_MATH_DATALOG/blob/main/contributions/17-rejeu-progressif.md).

[Sommaire, statut scientifique et bibliographie](../README.md) · [Métadonnées de citation](../CITATION.cff)
