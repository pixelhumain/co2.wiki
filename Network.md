#Tutoriels vidéo de prise en main

1. Découverte de l’interface de navigation de la carte Communecter (sans compte): https://youtu.be/XcuYgWg5zj0

2. Créer un compte Communecter via module network: https://youtu.be/hK5JaYYj0KA

3. Ajout d'une organisation: https://youtu.be/DTuzy7bWo-0

4. Modifier une fiche: https://youtu.be/fqt_fkV0Mfo

5. Créer une carte personnalisée: https://youtu.be/OOnEnxjhr-I

#Création d'un module Network personnalisé

Exemple d'utilisation du module network:

https://github.com/pixelhumain/pixelhumain/tree/master/ph/themes/network/views/layouts/params

On édite le fichier json sous gist : http://gist.github.com/

On peut ensuite passer la paramètres en complétant https://www.communecter.org/?network=

* soit en utilisant rawgit
* soit en utilisant directement la fonction "raw" de gist (utile pour le déboggage)
## Exemples
https://www.communecter.org/?network=https://gist.githubusercontent.com/SimonSarazin/1077a5eab3f422372f8af7815ccad56e/raw/ee1bee2dc026e362d977149560d73c40ba5f3aa7/communslille

## COMPOSITION DU JSON NETWORK

### Header
//Nom de la carte afficher dans la banniere du haut

   ```
"name" : "BretagneTelecomIlletVilaine",
```

```
"mode" : "server",
```

// Pour ajouter son logo : 

```
"logo" : "http://monsite.ext/mel.png",
```

//Parametres pour afficher des fonctionnalités sur la carte. 

```
"skin" : {
        "logo" : false,
        "title" : false,
        "displayScope" : false,
        "displayCommunexion" : false,
        "profilBar" : false,
        "displayButtonGridList" : false,
        "class" : {
            "mainContainer" : false
        },
        "iconeAdd" : false,
        "iconeSearchPlus" : false,
        "loginTitle":""
},
```


### Filtrage dans la carte

```
"filter" : {
//Filtrer par type (organizations, events, )
        "types" : false,
//Filtrer par tag
        "tags" : true,
//Parametre de filtrage
paramsFiltre : { conditionBlock : "and" | "or" , conditionTagsInBlock : "and" | "or" },
//Par defaut si on ne met pas de paramsFiltres , les filtres agiront ainsi :
//- les tags dans un même block agissent comme des "OU"
//- entre les blocks comme des "ET"
//l'option "conditionBlock" permet de définir comment agissent les tags entre les blocks
//l'option "conditionTagsInBlock" permet de définir comment agissent les tags dans un block 


//Liste des section de filtre
        "linksTag" : {
//Nom de la section
          "Se nourrir" : {
                "tagParent" : "Alimentation",
                "background-color" : "#f5f5f5",
//Lien vers le logo de la section                
"image" : "Alimentation.png",
"tags" : {
//Filtre checkbox nom_du_filtre_visible : nom_du_tag_dans_communecter
                    "Amap" : "Amap",
                    "magasin de producteurs" : "MagasinDeProducteurs",
                    "Groupement d'achat" : "GroupementDAchat",
```
### Assigner plusieurs tags pour un filtre
```
"Nord" : ["Nord","MEL"],
```
### Requete transmise à Communecter pour afficher des resultats lors de l'ouverture de la carte

```
"request" : {
```

//Clé fournit par Communecter pour accéder aux données (MANDATORY)

```
"sourcekey" : "BretagneTelecom",
```

//Nombre de points remonté par requête
```
"pagination" : 1000,
```

//Type de recherche dans la DB communecter (MANDATORY)
```
"searchType" : ["organizations", "projects", "events"],
```

//Le tag principal des points remontés ou créés via la carte auront le tag mentionné.
```
"mainTag" : ["TiersLieux" ]
```
//Filtrer par tags
```
"searchTag" : ["Nord","MEL"],
```

//Filtrer par Région
```
"searchLocalityREGION" : ["POLYNESIE"],
```

La liste des régions à utiliser est ci dessous. C'est à suivre à la lettre pour que cela fonctionne. 

//Filtrer par département : 
```
"searchLocalityDEPARTEMENT" : ["ISERE"],
```

//Filtrer par Ville : 
...
"searchLocalityNAME" : ["LYON"],
```

La liste des Département à utiliser est ci dessous.

## LISTES

### Liste Régions 
- "Île-de-France"
- "NOUVELLE-CALEDONIE"
- "POLYNESIE"
- "Bourgogne-Franche-Comté"
- "Aquitaine-Limousin-Poitou-Charentes"
- "Alsace-Champagne-Ardenne-Lorraine"
- "Normandie"
- "Mayotte"
- "Nord-Pas-de-Calais-Picardie"
- "Languedoc-Roussillon-Midi-Pyrénées"
- "Provence-Alpes-Côte d'Azur"
- "Pays de la Loire"
- "Auvergne-Rhône-Alpes"
- "Guadeloupe"
- "Martinique"
- "Bretagne"
- "Centre-Val de Loire"
- "Corse"
- "Guyane"
- "La Réunion"

### Liste Départements 
- "ESSONNE"
- "YONNE"
- "TERRITOIRE DE BELFORT"
- "HAUTE-VIENNE"
- "VOSGES"
- "VAL-D'OISE"
- "SEINE-MARITIME"
- "MAYOTTE"
- "SEINE-ET-MARNE"
- "YVELINES"
- "DEUX-SEVRES"
- "SOMME"
- "TARN"
- "TARN-ET-GARONNE"
- "VAR"
- "VAUCLUSE"
- "VENDEE"
- "VIENNE"
- "PAS-DE-CALAIS"
- "PUY-DE-DOME"
- "PYRENEES-ATLANTIQUES"
- "HAUTES-PYRENEES"
- "PYRENEES-ORIENTALES"
- "BAS-RHIN"
- "HAUT-RHIN"
- "RHONE"
- "HAUTE-SAONE"
- "SAONE-ET-LOIRE"
- "SARTHE"
- "SAVOIE"
- "ISERE"
- "HAUTE-SAVOIE"
- "PARIS"
- "GUADELOUPE"
- "MARTINIQUE"
- "LOT-ET-GARONNE"
- "LOZERE"
- "ARDECHE"
- "MAINE-ET-LOIRE"
- "LOIRE-ATLANTIQUE"
- "MANCHE"
- "MARNE"
- "HAUTE-MARNE"
- "MAYENNE"
- "MEURTHE-ET-MOSELLE"
- "MEUSE"
- "MORBIHAN"
- "MOSELLE"
- "NIEVRE"
- "NORD"
- "OISE"
- "ORNE"
- "COTES-D'ARMOR"
- "CREUSE"
- "DORDOGNE"
- "DOUBS"
- "DROME"
- "EURE"
- "EURE-ET-LOIR"
- "FINISTERE"
- "GARD"
- "HAUTE-GARONNE"
- "GERS"
- "GIRONDE"
- "HERAULT"
- "ILLE-ET-VILAINE"
- "INDRE"
- "INDRE-ET-LOIRE"
- "JURA"
- "LANDES"
- "LOIR-ET-CHER"
- "LOIRE"
- "ALLIER"
- "HAUTE-LOIRE"
- "CANTAL"
- "LOIRET"
- "LOT"
- "AIN"
- "AISNE"
- "ALPES-DE-HAUTE-PROVENCE"
- "HAUTES-ALPES"
- "ALPES-MARITIMES"
- "ARDENNES"
- "ARIEGE"
- "AUBE"
- "AUDE"
- "AVEYRON"
- "BOUCHES-DU-RHONE"
- "CALVADOS"
- "CHARENTE"
- "CHARENTE-MARITIME"
- "CHER"
- "CORREZE"
- "CORSE-DU-SUD"
- "HAUTE-CORSE"
- "COTE-D'OR"
- "HAUTS-DE-SEINE"
- "SEINE-SAINT-DENIS"
- "VAL-DE-MARNE"
- "GUYANE"
- "REUNION"


# Liste des Networks existants : 
 
- Communs dans la région Hauts de France : https://www.communecter.org/?network=https://gist.githubusercontent.com/SimonSarazin/1077a5eab3f422372f8af7815ccad56e/raw/ee1bee2dc026e362d977149560d73c40ba5f3aa7/communslille 

- Pratiques collaboratives bretonnes : https://www.communecter.org/?network=BretagneTelecom 

