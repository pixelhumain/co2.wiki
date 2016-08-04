#REST Services 
* Almost every actions could be exposed as a REST service.

#Documentation about REST Services
## Register a new user
* url : xxxxx.communecter.org/communecter/person/register
* params dans le post :
    * name : string
    * username : string. Unique on the plateforme
    * email : well formated email
    * cp : existing postalCode
    * geoPosLatitude : float
    * geoPosLongitude : float
    * pwd : non encrypted password
    * city : String Insee code
    * pendingUserId : String. Si l'utilisateur est déjà en base de données (il a été invité et son profil est temporaire), son identifiant est passé en paramètre. Dans ce cas l'utilisateur n'est pas créé mais il est mis à jour.

* Retour (json) : 
    * result : boolean
    * msg : String : message d'erreur
    * id : identifiant de l'utilisateur nouvellement créé.

* Fonctionnement :
    * L'utilisateur est créé en base de données.
    * Il n'est pas encore validé et ne pourra pas se logguer
    * Un mail lui est envoyé avec un lien de validation pour activer son compte
    * En version beta, il y a un flag betaTester qui est possitionné pour filtrer les utilisateurs beta testeur. Par défaut, il est à false.

Le code utilisé est ici : citizenToolKit/controllers/person/RegisterAction.php

