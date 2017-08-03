Sur le schéma suivant, on peut voir une vue d'enssemble de tout le chantier sur l'intéropérabilité de Communecter avec divers sources.

![Schéma explicatif de l'intéropérabilité de Communecter avec diverses sources](https://github.com/GrondinDam/co2/blob/copedia/docs/interop_schema.png)

A gauche on à la liste des sources extérieurs sur lesquelles on récupère les données : 
* Wikidata
* Wikipédia 
* OpenStreetMap
* OpenDataSoft (la base SIRENE)
* Data.gouv
* Datanova (les enseignes La Poste)
* Pôle Emploi
* SCANR

Au milieu, le processus de Convertion des données (détails sur la prochaine figure)

A droite, l'affichage des données converties sur le site de Communecter ainsi que des exemple d'usage deces données par des sites exterieurs.

Le schéma suivant décrit en détail la convertion des données sémantiques.

![Détail dela convertion Sémantique](https://github.com/GrondinDam/co2/blob/copedia/docs/conversion_semantique.png)


# We interoperate with 

## using their API 

### Wikidata 

For any city, We retreive main information available on Wikidata

The process is the following : 

   * We choose a geographic scope (a country) to filter
   * We call our own semantic convert system (**[doc avaible here](https://github.com/pixelhumain/co2/wiki/Doc-de-l'API#convert--r%C3%A9cup%C3%A9rer-des-donn%C3%A9es-en-onthologie-ph)**) : 

The convert system will interrogate the Wikidata API to get data in JSON (the next exemple is for the city of Saint-Denis capital city of Réunion island : 

`https://query.wikidata.org/sparql?format=json&query=SELECT%20DISTINCT%20%3Fitem%20%3FitemLabel%20%3FitemDescription%20%3Fcoor%20%3Frange%20WHERE%20{%0A%20%3Fitem%20wdt%3AP131%20wd%3AQ47045.%0A%20%3Fitem%20%3Frange%20wd%3AQ47045.%0A%20%3Fitem%20wdt%3AP625%20%3Fcoor.%0A%20SERVICE%20wikibase%3Alabel%20{%20bd%3AserviceParam%20wikibase%3Alanguage%20%22fr%22.%20}%0A}`

And convert this data in the pivot language named "PH onthology" 

`/ph/api/convert/wikipedia?url=https://www.wikidata.org/wiki/Special:EntityData/Q47045.json`

**[Exemple Wikidata here](https://github.com/pixelhumain/co2/wiki/Doc-de-l'API#exemple-wikidata-)**

* We'll want to contributing back any extra data we can offer with **[COpédia](https://github.com/pixelhumain/co2/wiki/Cop%C3%A9dia)** (coming soon) 

### DBpedia
* For any city, We retreive main information available on Wikipedia 

### OpenStreetMap
* For any city, we retreive main information avaible on OSM
* Wee'll want to contributin back any extra data we can offer with **[COSM](https://github.com/pixelhumain/co2/wiki/COSM)** (coming soon)

### Data.gouv
* For any city, we retreive main information of the organizations placed in this city

### Pôle emploi 
* For any city, we retreive all the job offer. (no exact localisation of the job place)

### OpenDataSoft (SIREN database)
* For any city, we retreive all the organizations and the association of the SIREN's database.

### ScanR ( National Education ) 
* For any city, we retreive main information from the national education of France

* Datasets used : 
    * Public or private research and development structures
    * Member of the university institute of France

### Datanova ( La Poste ) 
* For any city, we retreive the location of all buildings of La Poste

## Smart Citizen (coming soon)
* onclick : we'll show all SCK kits for a given city

## Umaps (coming soon)
* POI's of type geoJson, on click we show the content on our map  

## WordPress RSS (coming soon)
* any WP blog's RSS can be pluggued to an elements wall 

## using an iframe

## FramaPads
* users can use Framapads from inside CO(simple Iframe)