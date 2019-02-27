# Foire aux questions

- [Quelles sont les places de marché supportées](#quelles-sont-les-places-de-march%C3%A9-support%C3%A9es)
- [Comment trouver une page avec des revendeurs](#comment-trouver-une-page-avec-des-revendeurs)
- [Est-il possible d'ajouter d'autres places de marché](#est-il-possible-dajouter-dautres-places-de-march%C3%A9)
- [Pourquoi supporter la place de marché Amazon](#pourquoi-supporter-la-place-de-march%C3%A9-amazon)
- [Pourquoi la FNAC n'est pas supportée](#pourquoi-la-fnac-nest-pas-support%C3%A9e)
- [OxSirene vérifie-t-il la provenance du produit](#oxsirene-v%C3%A9rifie-t-il-la-provenance-du-produit)
- [Pourquoi avoir choisi le navigateur Chrome](#pourquoi-avoir-choisi-le-navigateur-chrome)
- [La distance ne correspond à la distance réelle](#la-distance-ne-correspond-%C3%A0-la-distance-r%C3%A9elle)
- [Pourquoi ne pas afficher le bilan carbone](#pourquoi-ne-pas-afficher-le-bilan-carbone)
- [Certains revendeurs sont absents de l'estimation](#certains-revendeurs-sont-absents-de-lestimation)
- [L'extension ne fonctionne pas](#lextension-ne-fonctionne-pas)

## Quelles sont les places de marché supportées

Les places de marché supportées dans la version 0.1 sont :

- [Amazon France](https://www.amazon.fr).
- [Cdiscount](https://www.cdiscount.com).

## Comment trouver une page avec des revendeurs

Lors de la visite d'une page produit, l'extension tente de détecter la présence de revendeurs, et indique le résultat en faisant varier la [couleur de son icône](Prise-en-main#codes-couleurs).

Selon le site de vente en ligne, les revendeurs ne sont pas systématiquement affichés sur la page produit, rendant la détection incomplète, voire impossible.

Des liens permettent d'afficher la liste des revendeurs.

Par exemple, sur **Amazon**, il est possible de cliquer sur un des liens suivants :

- "*N* d'occasion à partir de".
- "*N* neufs à partir de".

Par exemple :

![Trouver des revendeurs](assets/find_resellers.png)

Une fois sur la page des revendeurs, l'extension sera en mesure de les détecter, entraînant le passage de son icône à la couleur verte.

## Est-il possible d'ajouter d'autres places de marché

Il a été prévu dès le démarrage du développement d'[OxSirene-Server](https://github.com/michelcaradec/oxsirene-server) un mécanisme de connecteurs permettant d'ajouter des places de marché.

Ce mécanisme implique la modification d'OxSirene-Server (mais pas celle d'OxSirene-Chrome, la récupération de nouvelle fonctionnalités se faisant dynamiquement via l'[API](https://github.com/michelcaradec/oxsirene-server/wiki/API)).

## Pourquoi supporter la place de marché Amazon

Amazon est le premier site de vente en ligne en France [1], et l'un des premiers distributeurs dans le monde [2].

Supporter cette plateforme d'achat permet donc de s'adresser à un maximum d'utilisateurs.

- [1] [Quels sont les 15 sites e-commerce les plus visités en France ? [Classement]](https://www.lsa-conso.fr/quels-sont-les-15-sites-e-commerce-les-plus-visites-en-france-classement,238701).
- [2] [Amazon, 4ème plus gros distributeur mondial (Etude Deloitte)](https://viuz.com/annonce/2019/01/18/amazon-4eme-plus-gros-distributeur-mondial-etude-deloitte/).

## Pourquoi la FNAC n'est pas supportée

Le site de la FNAC ne permet pas d'accéder à des informations revendeur suffisamment détaillées pour établir le lien avec les services de recherches utilisés par OxSirene (en particulier **[SIRENE](https://www.sirene.fr/)**, service public d’identification des entreprises).

## OxSirene vérifie-t-il la provenance du produit

OxSirene ne travaille que sur la [distance](#la-distance-ne-correspond-à-la-distance-réelle) entre le revendeur et le lieu de livraison.

C'est au consommateur de vérifier la provenance du produit qu'il souhaite acquérir (par exemple en prenant contact avec le revendeur, dont l'accès aux informations est simplifié par l'utilisation de cette extension).

## Pourquoi avoir choisi le navigateur Chrome

A titre personnel, j'utilise **[Firefox](https://www.mozilla.org/fr/firefox/)**.

Le pragmatisme m'a néanmoins poussé à choisir [Chrome](https://www.google.fr/chrome/), ceci afin de toucher le maximum de personnes (Chrome détenant plus de 60% des parts de marché des navigateurs dans le monde [1], un peu moins de 50% en France [2]).

Il semble néanmoins que le portage d'une extension Chrome vers Firefox soit chose relativement aisée [3].

- [1] [Parts de marché des navigateurs web](https://fr.wikipedia.org/wiki/Parts_de_marché_des_navigateurs_web).
- [2] [Parts de marché des navigateurs web en 2018 (France et Monde)](https://www.leptidigital.fr/webmarketing/parts-de-marche-navigateurs-web-10814/).
- [3] [Portage d'une extension Google Chrome](https://developer.mozilla.org/fr/docs/Mozilla/Add-ons/WebExtensions/Porting_a_Google_Chrome_extension).

## La distance ne correspond à la distance réelle

Le calcul de la distance s'effectue sur la base d'une formule élaborée par le **[Certu](https://www.cerema.fr/fr)** [1], dans le cadre d'une étude sur le "calcul a posteriori des distances dans les enquêtes ménages déplacements".

Il a ainsi été décidé de calculer la distance d'un trajet routier sur la base de la distance [orthodromique](https://fr.wikipedia.org/wiki/Orthodromie), sur laquelle on applique un coefficient de redressement prenant en compte la sinuosité du réseau, et qui est ici fixé à **1.4**.

- [1] Centre d'études sur les réseaux, les transports, l'urbanisme et les constructions publiques.

## Pourquoi ne pas afficher le bilan carbone

Cette fonctionnalité a pourtant été prévue dès l'origine de ce projet, l'objectif étant de restituer la contribution au bilan carbone d'une livraison, sur la base de la [distance](#la-distance-ne-correspond-à-la-distance-réelle) à parcourir entre le revendeur et le client.

Il y a néanmoins plusieurs inconnues dans cette équation, qui rendent son calcul pour le moins hasardeux :

- On ne connaît pas le poids de produit à livrer.
- Un produit est rarement livré seul, il faudrait donc connaître le poids total de la cargaison transportée.
- Le mode de transport est inconnu. Même si l'on peut partir sur l'hypothèse d'un transport routier avec un camion de taille moyenne (encore faut-il s'entendre sur ce qu'est une taille moyenne), il restera à déterminer d'autres caractéristiques comme la consommation au kilomètre.

Enfin, on peut considérer que l'utilisateur déduira de lui-même que moins la distance de livraison est grande, moins le bilan carbone sera important.

## Certains revendeurs sont absents de l'estimation

Il existe plusieurs raisons expliquant l'absence d'un revendeur de l'estimation, alors que celui-ci est présent dans la [page des revendeurs](#comment-trouver-une-page-avec-des-revendeurs) :

- La détection des revendeurs ne porte que sur la **première page** des revendeurs. Les pages suivantes ne sont pas analysées, ce qui exclue de fait les revendeurs présents sur celles-ci.
- Seuls les revendeurs dont la structure commerciale est **installée en France** sont pris en compte. Ceci s'explique par l'utilisation du service [SIRENE](https://www.sirene.fr/) [1], qui ne référence que les établissements présents sur le territoire français.

- [1] [OxSirene-Server : Service SIRENE](https://github.com/michelcaradec/oxsirene-server/wiki/SIRENE).

## L'extension ne fonctionne pas

Se reporter à la page Wiki [Résolution de problèmes](Resolution-problemes).
