# Peut-on émettre et vérifier les modèles de retrait un à un ?

**Toyin Chancel Arnold Lazare WANVOEGBE** · Fiche D18 · 12 décembre 2026

Argument de correction et banc d'essai · Campagnes exp117–exp119

Le [lecteur progressif](17-rejeu-progressif.md) vérifie chaque modèle dès sa réception. Comment éviter que le producteur ait à construire le document complet avant d'envoyer la première ligne ?

## Du support aux lignes du certificat

Soit C la clôture d'un programme Datalog positif sur un domaine fini. On fixe le niveau de calcul et les sources S d'une dérivation validée du but q. On réduit S par retraits successifs qui préservent q. Si un retrait fait perdre q, tout retrait ultérieur de cette même source dans un ensemble plus petit fait encore perdre q, par monotonie. Le support final M est minimal par inclusion. L'ordre des essais peut influencer le choix de M.

Numérotons les sources de M. À chaque fait a, associons un vecteur dont le bit i vaut 1 si a appartient à C(M ∖ {fᵢ}). On initialise chaque source avec tous les bits sauf le sien. Les conjonctions utilisent l'intersection et les dérivations alternatives l'union. Projeter sur i commute avec ces opérations. Par récurrence sur les tours de saturation, chaque coordonnée donne le calcul séparé correspondant, jusqu'au point fixe.

Le producteur écrit M et une dérivation de q, puis, pour chaque source fᵢ, les seuls faits du modèle extérieurs à M. La source fᵢ ne peut réapparaître dans ce modèle, car celui-ci contiendrait alors M et donc q. Le lecteur réintroduit les autres sources, vérifie la clôture et l'absence de q. Tout sous-ensemble strict de M omet au moins une source et est donc couvert par l'un de ces contrôles. Il faut conserver l'association entre source et bit si l'ordre d'écriture diffère de l'ordre de calcul.

## Mesures et limites

Les 1 049 comparaisons donnent les mêmes octets que la compression du document complet. Les deux chaînes utilisent le même lecteur progressif. La mesure inclut la préparation de la preuve, le contexte, l'émission et le contrôle final, avec programme et faits déjà chargés.

Sur sept profils, l'émission directe réduit le pic d'allocations Python. Sur l'arbre équilibré à 96 sources, le pic passe de 7 186 300 à 921 674 octets, soit une baisse de 87,2 %. La table des vecteurs reste en mémoire. Sur le chemin à 24 sources, le temps médian augmente de 357 à 556 ms lors de cette série de quatre passages. Ces mesures locales ne garantissent aucun gain de latence.

Sur 133 contrôles ciblés, le lecteur confirme 28 certificats, constate 42 erreurs et laisse 63 contrôles sans conclusion. Un budget épuisé avant la lecture d'un défaut ne permet aucune conclusion sur ce défaut. Les limites portent sur les octets, les occurrences de faits reconstituées et les candidats examinés pendant les jointures de clôture.

## Travaux voisins

La [minimalité pour un prédicat monotone](https://doi.org/10.1007/978-3-642-39799-8_39), les [circuits de provenance Datalog](https://doi.org/10.5441/002/icdt.2014.22) et les [supports minimaux en Datalog récursif](https://arxiv.org/abs/2607.16443) fournissent des cadres antérieurs. Cette fiche documente un protocole expérimental. La recherche d'antériorité sur sa combinaison précise reste ouverte.

## Citation de la fiche

Toyin Chancel Arnold Lazare WANVOEGBE (2026). *Peut-on émettre et vérifier les modèles de retrait un à un ?* Fiche D18 de *Datalog positif typé sur ensembles finis — preuves, supports et certificats*, version 1.1.0. [Version en ligne](https://github.com/chancelwanvoegbe-arch/LAB_MATH_DATALOG/blob/main/contributions/18-emission-directe.md).

[Sommaire, statut scientifique et bibliographie](../README.md) · [Métadonnées de citation](../CITATION.cff)
