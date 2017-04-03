# Get : Récupérer des informations

Depuis l'API vous avez la possibilité de récupérer différentes informations en provenance de Communecter :
 
* `[citoyens]` Citoyen
* `[organizations]` Organisation
* `[projects]` Projet
* `[events]` Événement
* `[needs]` Besoin
* `[news]` News

## Récupérer toutes les entités

`/ph/communecter/data/get/type/[projects || citoyens || organizations || events || needs || news]`

Exemple : `/ph/communecter/data/get/type/organizations/`

Pour voir la description du résultat aller dans la rubrique [["Les attributs"|https://github.com/pixelhumain/communecter/wiki/5---Doc-de-l'API#les-attributs]]

## Paramétrer la recherche

Vous avez la possibilité d'ajouter des paramètres pour peaufiner votre recherche : 
* `[id]` Identifiant
* `[tags]` Tags
* `[insee]` Code Insee
* `[format]` Format

### Récupérer une entité via son identifiant

`/ph/communecter/data/get/type/(projects || citoyens || organizations || events || news)/id/[id_entity]`

Exemple : `/ph/communecter/data/get/type/organizations/id/57186ed894ef47210d7b242d`

### Rechercher par tags

Vous avez la possibilité de paramétrer la recherche des entités en fonctions des tags.
Vous pouvez ajouter plusieurs tags qui devront être séparé par une virgule.
Par défauts, si vous avez mis plusieurs tags, il suffit pour l'entité d'avoir un de ces tags pour être affiché. Si vous souhaitez que l'entité possède tout les tags alors il faut mettre le paramètre suivant : `/multiTags/true`

Exemple : 
* `/ph/communecter/data/get/type/organizations/tags/NuitDebout`
* `/ph/communecter/data/get/type/organizations/tags/NuitDebout,Commun`
* `/ph/communecter/data/get/type/organizations/tags/NuitDebout,Commun/multiTags/true`


### Rechercher par Insee
 
Si vous connaissez le code Insee de votre commune, vous pouvez faire une recherche via ce code Insee.
Exemple : `/ph/communecter/data/get/type/organizations/insee/33402`

## Formats

L'API prend en compte différents formats pour le résultat. Par défaut, c'est le format que propose Communecter.
Nous prenons aussi en comptes les formats suivant : 

* SCHEMA  `/ph/communecter/data/get/type/organizations/format/schema`
* PLP  `/ph/communecter/data/get/type/citoyens/format/plp`
* RSS `/ph/api/news/get/format/rss`
* KML `/ph/api/event/get/format/kml`
* GEOJSON `/ph/api/person/get/format/geojson`
* CSV `/ph/api/person/get/format/geojson`

Attention certains formats ne retourne pas forcement toutes les entités, voici la liste pour chaque format.

COMMUNECTER
* `[citoyens]` Citoyen
* `[organizations]` Organisation
* `[projects]` Projet
* `[events]` Événement
* `[needs]` Besoin
* `[news]` News

SCHEMA
* `[citoyens]` Citoyen
* `[organizations]` Organisation
* `[projects]` Projet
* `[events]` Événement
* `[needs]` Besoin
* City
* `[news]` News

PLP
* `[citoyens]` Citoyen

KML
* `[citoyens]` Citoyen
* `[organizations]` Organisation
* `[projects]` Projet
* `[events]` Événement
* `[needs]` Besoin
* City
* `[news]` News

GEOJSON
* `[citoyens]` Citoyen
* `[organizations]` Organisation
* `[projects]` Projet
* `[events]` Événement
* `[needs]` Besoin
* City
* `[news]` News

CSV 

*`[organizations]` Organisation

## Les attributs

Ici, vous aurez la description de tout les attribues des différentes entités qui sont retournés via l'API.

### Format Communecter

Exemple : 
meta : 
* `limit` Nombre d'entités retournée
* `next` url retournant la suite des entités
* `previous` url retournant la liste précédente des entités

`entities` toutes les entités en leurs identifiants en clé
* `name` Nom de l'entité
* `image` Url de l'image de profil de l'entité
* `urlCommunecter` Url de la fiche de l'entité sur Communecter
* `urlApi` Url qui retourne les informations d'une entité via l'API
* `address`
    * `streetAddress` Numéro et nom de la rue
    * `postalCode` Code postal
    * `addressLocality` Nom de la commune
    * `addressCountry` Nom du Pays
    * `codeInsee` Code Insee de la commune
* `geo` 
    * `latitude`
    * `longitude`
* `geoPosition` Autre format pour la position géographique de l'entité
* `shortDescription` Courte description de l'entité
* `description` Description de l'entité.
* `email` L'email de l'entité.
* `phone` L'ensemble des numéros de téléphones de l'entité ( fixe, mobile et fax)
* `socialNetwork` L'ensemble des liens vers les autres réseaux sociaux de l'entité
* `tags` Tous les tags associés à l'entité
* `links` Les différents liens que l'entité a avec les autres : 
    * `memberOf` Liste des organisations dont l'entité est membre
    * `projects` Liste des projets dont l'entité contribue
    * `events` Liste des événements dont l'entité est invitée ou participe
    * `followers` Liste des citoyens dont l'entité suit.
    * `members` Liste des citoyens membres de l'entité.
    * `needs` Liste des besoins de l'entité.

# Convert : Récupérer des données en onthologie PH
Depuis l'API, vous avez la possibilité de convertir les données en GeoJson que vous posédez directement en onthologie PH.

* `[geojson]` GeoJson

## Obtenir l'ontologie ph pour un type d'élément donnée via une url

`/ph/communecter/api/convert/geojson/type/[organizations || citoyens || events || projects]?url="http://votreurl"` 

Exemple : `/ph/communecter/api/convert/type/organizations?url=http://umap.openstreetmap.fr/en/datalayer/276610/

### Cas particuliers : les Umap

L'API permet de convertir les données geojson d'une umap donné via la paramètre "url"

Exemple : `/ph/communecter/api/convert/type/organizations?url=http://umap.openstreetmap.fr/fr/map/carte-pour-faire-des-tests_62176#13/44.7825/-0.3700`

On peut aussi mettre en paramètre l'url courte d'une umap (visible en appuyant sur le bouton partager à gauche de la umap): 

Exemple : `/ph/communecter/api/convert/type/organizations?url=http://u.osmfr.org/m/62176/`

Attention pour le moment, il faut que l'url soit en "http" et non pas en "https", retirez le "s" si tel est le cas.

## Obtenir l'ontologie ph pour un type d'élément donnée via un fichier

Il faut envoyer à l'API le paramètre "file" via méthode POST. (en utilisant curl ou RESTED par exemple)
 
#REST Services 
* Almost every actions could be exposed as a REST service.

#Documentation about REST Services
## Register a new user
* url : xxxxx.communecter.org/communecter/person/register
* params dans le post :
    * `name` string
    * `username` string. Unique on the plateforme
    * `email` well formated email
    * `cp` existing postalCode
    * `geoPosLatitude` float
    * `geoPosLongitude` float
    * `pwd :` non encrypted password
    * `city` String Insee code
    * `pendingUserId` String. Si l'utilisateur est déjà en base de données (il a été invité et son profil est temporaire), son identifiant est passé en paramètre. Dans ce cas l'utilisateur n'est pas créé, mais il est mis à jour.

* Retour (json) : 
    * `result` boolean
    * `msg` String : message d'erreur
    * `id` identifiant de l'utilisateur nouvellement créé.

* Fonctionnement :
    * L'utilisateur est créé en base de données.
    * Il n'est pas encore validé et ne pourra pas se logguer
    * Un mail lui est envoyé avec un lien de validation pour activer son compte
    * En version bêta, il y a un flag `betaTester` qui est positionné pour filtrer les utilisateurs bêta testeur. Par défaut, il est à `false`.

Le code utilisé est ici : [citizenToolKit/controllers/person/RegisterAction.php](citizenToolKit/controllers/person/RegisterAction.php) (lien mort)