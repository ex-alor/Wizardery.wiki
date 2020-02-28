## Cahier des charges
### Objectifs
Le but de ce projet est de réaliser une application permettant à ses utilisateurs de trouver facilement les ressources nécessaires pour organiser des parties de jeu de rôle papier.

Le jeu de rôle papier est une histoire interactive avec un narrateur (appelé maître de jeu). Les joueurs incarnent les personnages principaux de cette histoire et la font évoluer par leurs choix.

L'application présenterait différents jeux de rôles avec, pour chacun, une courte description de l'univers du jeu ainsi que ses règles.

Les utilisateurs pourront aussi ajouter de nouveaux jeux.
### Fonctionnalités de base
* User
    * CRUD
    * connection avec email
    * rôles: Visitor (pas connecté), User (connecté), Admin
    * jeux favoris
* Jeu de rôle
    * CRUD
    * nom
    * utilisation de la synthaxe markdown
        * description
        * règles

### Fonctionnalités supplémentaires
* User
    * scénarii favoris
* Jeu de rôle
    * fiche de personnage vièrge (pdf téléchargeable)
    * scénarii liés au jeu
* Scénario
    * nom
    * utilisation de la synthaxe markdown
        * description
        * scénario (texte)
    * fiches de personnage préfaits (pdf)