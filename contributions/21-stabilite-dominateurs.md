# Un témoin inchangé garantit-il les mêmes dominateurs ?

**Toyin Chancel Arnold Lazare WANVOEGBE** · [ORCID](https://orcid.org/0009-0002-4339-4591) · Fiche D21 · 12 décembre 2026

Expériences sur graphes orientés finis et certificats de support · Campagnes exp128–exp133

## Un contre-exemple à trois sommets

Prenons 0 pour origine et les deux arcs 0→1 et 0→2. Le chemin direct vers 2 est sa seule justification. Ajoutons l'arc 1→2. Le chemin direct reste l'unique plus court chemin, mais il existe désormais une autre justification. Retirer 0→2 ne suffit plus à faire perdre 2.

Ainsi, même l'égalité de l'arbre canonique entier ne garantit pas la stabilité des observations indispensables. La question concerne les mises à jour qui conservent le but. Si le but disparaît, on enregistre séparément cette perte.

## Critère après ajout d'un arc

On représente chaque observation de départ par un arc d'une origine auxiliaire s vers le sommet observé. Considérons un but q accessible dans G et une observation d telle que G privé de d ne relie plus s à q. Après ajout d'un nouvel arc (u,v), d cesse d'être indispensable exactement lorsque, dans G privé de d, s atteint u et v atteint q. L'accessibilité est réflexive.

En effet, un chemin simple qui évite d après la mise à jour doit emprunter le nouvel arc. Ses deux segments fournissent les deux accessibilités. Réciproquement, leur concaténation avec le nouvel arc donne une marche évitant d, dont on peut supprimer les cycles. Le sens inverse de la mise à jour explique l'apparition d'un dominateur lors d'un retrait.

## Vérification finie

Sur trois sommets étiquetés, six arcs dirigés sans boucles et trois observations de départ donnent 512 états. Il existe 2 304 paires d'états qui diffèrent par un ajout. Chaque paire est examinée pour chacun des trois buts.

| Comparaisons concernant un but | Nombre |
|---|---:|
| But déjà présent et conservé | 4 680 |
| But nouvellement accessible | 1 008 |
| Dominateurs modifiés parmi les buts conservés | 1 440 |
| Témoin entier inchangé malgré ce changement | 912 |

L'énumération indépendante de tous les chemins simples retrouve ces décomptes. Pour 528 des 1 152 couples état-but accessibles, les observations indispensables forment un sous-ensemble strict des feuilles du témoin choisi. Ces proportions décrivent uniquement cet univers fini.

## Autres résultats des campagnes

- **Réutilisation.** Le coût de validation des rangs dépend de leur disponibilité. Dans une étoile à 64 branches, reconstruire une seule branche est moins coûteux que vérifier la table complète.
- **Origines multiples.** À arêtes fixes, on peut retenir le meilleur chemin par origine, puis choisir le minimum global par longueur et suite des clés de la dernière règle jusqu'à la source. Un cas à quatre sommets change de sous-preuve tout en gardant la même clé finale.
- **Lots de certificats.** Sur une étoile à 13 buts, la mise en commun du contexte et des modèles identiques réduit la taille de 10 580 à 6 735 octets. Le prototype augmente le temps et le pic d'allocations sur les quatre profils mesurés.
- **Reprise.** Deux processus successifs ont permis 1 255 reprises sur deux flux figés. Le lecteur reconstitue son état en relisant le préfixe. Une empreinte de confiance conservée séparément est nécessaire pour identifier le point attendu.

## Portée et références

Les [dominateurs dynamiques](https://arxiv.org/abs/1604.02711), les [parcours à plusieurs origines](https://www.cs.princeton.edu/courses/archive/spring19/cos226/lectures/42DirectedGraphs.pdf), le [partage de calculs entre requêtes](https://arxiv.org/abs/cs/9910021) et la [reprise par journalisation](https://www.cs.rice.edu/~dbj/pubs/csur-rollback.pdf) ont des antécédents. La fiche décrit un critère élémentaire et des expériences reproductibles sur un programme d'accessibilité. Sa généralisation aux règles de Horn à prémisses conjointes reste à étudier. Aucune priorité scientifique n'est revendiquée.

## Citation de la fiche

Toyin Chancel Arnold Lazare WANVOEGBE (2026). *Un témoin inchangé garantit-il les mêmes dominateurs ?* Fiche D21 de *Datalog positif typé sur ensembles finis — preuves, supports et certificats*, version 1.4.0. [Version en ligne](https://github.com/chancelwanvoegbe-arch/LAB_MATH_DATALOG/blob/main/contributions/21-stabilite-dominateurs.md).

[Sommaire et bibliographie](../README.md) · [Métadonnées de citation](../CITATION.cff)
