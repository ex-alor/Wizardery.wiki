## Spécifications détaillées
### Fonctionnalités de base
* User
    * inscription
    * authentification
        * email et mot de passe
        * roles
            * user
            * guest
            * admin
    * profil
        * username
        * description
        * jeux de rôle favoris
    * suppression du compte
    * modifications
        * username
        * description
        * mot de passe
        * jeux de rôle favoris
* Jeu de rôle
    * création d'un jeu de rôle
        * nom
        * description
        * règles
        * créateur

### Fonctionnalités supplémentaires
* User
    * profil
        * image de profil
        * privé ou publique
        * scénarii favoris
* jeux de rôle
    * fiche de personnage vierge
        * téléchargeable en formaut PDF
    * création de scénarii (limité au Users)
        * utilisation de markdown
        * nom
        * description
        * quêtes
        * nb de joueurs (min, max, conseillé)
        * temps approximatif
        * difficulté
        * fiche de personnages préfaits
            * optionelle
            * téléchargeable en format PDF
        * créateur
    * modification de scénarii
        * affichage d'un 'patch note'
    * supression de scénarii