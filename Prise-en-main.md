# Prise en main

## Installation

Se reporter à la page [Installation](Installation) pour l'installation de l'extension.

## Utilisation

<!-- TODO: aide, gif animés, onboarding. -->

L'utilisation de l'extension s'effectue en suivant les étapes :

1. Naviguer sur une [place de marché](FAQ) en ligne, en [recherchant un produit](FAQ#comment-trouver-une-page-avec-des-revendeurs).

2. La [couleur](#codes-couleurs) de l'icône de l'extension change en fonction de la présence ou non d'un revendeur sur la page visitée.
3. Ouvrir l'extension en cliquant sur son icône.
4. En cas de première utilisation, une [découverte de l'extension](#mode-découverte) est proposée.
5. Indiquer le [lieu de la livraison](#lieu-de-livraison) (appuyer sur la touche <kbd>Entrée</kbd> pour valider).
6. Cliquer sur l'icône "loupe" pour lancer l'estimation.
7. L'analyse de la page produit et de ses revendeurs débute. Une barre de progression indique l'état d'avancement.
8. Le résultat de l'analyse apparaît. La liste des revendeurs est triée par ordre de proximité.

### Mode découverte

Le **mode découverte** (aussi appelé "onboarding") permet d'être accompagné dans l'apprentissage de l'extension, en présentant les différentes étapes à suivre. Ce mode est proposé lors de la première utilisation. Il est ensuite possible de le réactiver au travers des options, ou de le déclencher en cliquant sur le bouton d'aide.

### Codes couleurs

La couleur de l'icône de l'extension évolue en fonction de la page visitée.

| Icône | Description |
|---|---|
| ![Place de marché non supportée](assets/state_unknown.png) | La page n'est pas celle d'une place de marché supportée par OxSirene. |
| ![Place de marché supportée](assets/state_off.png) | La page, bien que faisant partie d'une place de marché supportée, ne contient pas de revendeurs. |
| ![Revendeurs identifiés](assets/state_on.png) | La page contient des revendeurs. Il est possible de lancer une recherche. |

### Lieu de livraison

Le lieu de livraison est nécessaire pour [calculer l'estimation](FAQ#la-distance-ne-correspond-%C3%A0-la-distance-r%C3%A9elle). Il n'a pas besoin d'être précis : un simple nom de rue, ou de ville suffit.

Lors de la première utilisation, l'extension tente de détecter la localisation de l'utilisateur, en se basant sur l'adresse IP communiquée par le navigateur internet. Ce mode de détection est approximatif, voire erroné en cas de connexion ne passant pas par un réseau Wifi (exemple : partage de connexion avec un smartphone).
