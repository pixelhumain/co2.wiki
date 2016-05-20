# Get : Récupéré les informations d'une ou plusieurs entités.

Communecter possède 4 entités : 
* Citoyen
* Organisation
* Projet 
* Evènement

Vous pouvez récupérer les informations d'une entité seulement si elle a autorisé l'accès à ces données via l'api, sinon vous ne pouvez récupérer que le nom et l'id.

## Récupéré une entité précise
/ph/communecter/data/get/type/(projects || citoyens || organizations || events)/id/[id_entity]

Exemple : /ph/communecter/data/get/type/organizations/id/57186ed894ef47210d7b242d

## Récupéré toute les entités
/ph/communecter/data/get/type/(projects || citoyens || organizations || events)

Exemple : /ph/communecter/data/get/type/organizations/

### Paramétrer la recherche

Vous avez la possibilité de paramétrer la recherche des entités en fonctions des tags, du source
Pour les tags , vous avez deux type de recherches : multiTags (true or false), si le multiTags est activé alors les entités retournés devront possédé l'ensemble des tags que vous aurez mis, sinon il suffit qu'il en possède seulement une pour l'afficher

Exemple : 
* /ph/communecter/data/get/type/organizations/tags/NuitDebout
* /ph/communecter/data/get/type/organizations/tags/NuitDebout,Nuit
* /ph/communecter/data/get/type/organizations/tags/NuitDebout,Nuit/multiTags/true


Code Insee ou sourceKey

* /ph/communecter/data/get/type/organizations/key/NuitDebout
* /ph/communecter/data/get/type/organizations/insee/33402

## Formats

L'api prend en compte différents pour le résultat. Vous avez le format que propose Communecter, vous pouvez  regarder les détails sur les attributs dans la partie suivant.
Nous prennons en comptes les formats suivant : 

* SCHEMA :  /ph/communecter/data/get/type/organizations/format/schema
* PLP :  /ph/communecter/data/get/type/citoyens/format/plp

## Les attributs retournés 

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