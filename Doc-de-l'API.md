# Get : Récupéré les informations.

Depuis l'api vous avez la possibilité de récuperer différente information en provenance de Communecter: 
* Citoyen [citoyens]
* Organisation [organizations]
* Projet [projects]
* Evènement [events]
* Besoin [needs]

## Récupéré toute les entités

/ph/communecter/data/get/type/[projects || citoyens || organizations || events || needs]

Exemple : /ph/communecter/data/get/type/organizations/

Pour voir la description du résultat aller dans la rubrique "Les attributs"

## Paramétrer la recherche

Vous avez la possibilité d'ajouter des paramètres pour peaufiné votre recherche : 
* Identifiant [id]
* Tags [tags]
* Code Insee [insee]
* Format [format]

### Récupérer une entité via son identifiants

/ph/communecter/data/get/type/(projects || citoyens || organizations || events)/id/[id_entity]

Exemple : /ph/communecter/data/get/type/organizations/id/57186ed894ef47210d7b242d

### Rechercher par tags

Vous avez la possibilité de paramétrer la recherche des entités en fonctions des tags.
Vous pouvez ajouter plusieurs tags qui devront être séparé par une virgule.
Par défaults, si vous avez mis plusieurs tags, il suffit pour l'entité d'avoir un de ces tags pour être affiché. Si vous souhaitez que l'entité possède tout les tags alors il faut mettre le parametre suivant : /multiTags/true

Exemple : 
* /ph/communecter/data/get/type/organizations/tags/NuitDebout
* /ph/communecter/data/get/type/organizations/tags/NuitDebout,Commun
* /ph/communecter/data/get/type/organizations/tags/NuitDebout,Commun/multiTags/true


### Rechercher par insee
 
Si vous connaissez le code insee de votre commune, vous pouvez faire une recherche via se code insee
Exemple : /ph/communecter/data/get/type/organizations/insee/33402

## Formats

L'api prend en compte différents formats pour le résultat. Par défaut, c'est le format que propose Communecter.
Nous prenons aussi en comptes les formats suivant : 

* SCHEMA :  /ph/communecter/data/get/type/organizations/format/schema
* PLP :  /ph/communecter/data/get/type/citoyens/format/plp

Attention certains formats ne retourne pas forcement toutes les entités, voici la liste pour chaque format.

COMMUNECTER :
* Citoyen [citoyens]
* Organisation [organizations]
* Projet [projects]
* Evènement [events]
* Besoin [needs]

SCHEMA : 
* Citoyen [citoyens]
* Organisation [organizations]
* Projet [projects]
* Evènement [events]
* Besoin [needs]
* City

PLP : 
* Citoyen [citoyens]

## Les attributs

Ici, vous aurez la description de tout les attribues des différentes entités qui sont retourner via l'api.

### Format Communecter

Exemple : 
meta : 
* limit : Nombre d'entité retournée
* next : url retournant la suite des entités
* previous : url retournant la liste précédente des entités

entities : toutes les entités en leurs identifiants en clé
* name : nom de l'entité
* address :
    * streetAddress : Numéro et nom de la rue
    * postalCode : Code postal
    * addressLocality : Nom de la commune
    * addressCountry : Nom du Pays
    * codeInsee : Code insee de la commune
* geo 
    * latitude : 
    * longitude

* tags : Tous les tags associés à l'entités
* description : Description de l'entité.
* shortDescription : Courte description de l'entité
* links : les différents que l'entité a avec les autres