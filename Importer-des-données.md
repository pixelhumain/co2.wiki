### Organisations

Type de fichiers autorisés : 
* CSV 
* JSON

Règles : 
* Les doublons sont INTERDIT : Une organisation ne doit apparaître qu'une seule fois dans le fichier
* Avant de mettre un organisme, vérifier qu'il n'existe pas sur communecter.org
* NE pas mettre formations/projets/ qui peuvent être regroupés dans une seule organisation.

Informations obligatoires : 
* Nom de l'organisme
* Code Postal
* Ville
* Type : (Association, Groupe, Entreprise ou Groupe Gouvernemental)

Informations optionnelles : 
* Téléphones
         * Format recommandé : "+33 6 00 00 00 00")
         * Si plusieurs numéros, mettre un seul numéro par colonne)
         * On peut en ajouter autant qu'on le souhaite
         * Différents types de téléphone : Mobile, Fixe et Fax
* URL
* Description
* Numéro et nom de la voie
* Email
* Tags ( Si plusieurs tags, mettre un seul tags par colonne)
* Site Web
* Latitude / Longitude
* Contact ? : 
         * Nom et Prénom du contact
         * Rôle du contact au sein de l'organisme
         * Téléphone du contact ( Si plusieurs numéros, mettre un seul numéro par colonne)
         * Email du contact



# Code
`{`
    `"_id" : ObjectId("STRING"),`
    `"name" : "STRING",`
    `"email" : "STRING",`
    `"type" : "STRING",`
    `"address" : {`

            `"@type": "PostalAddress",`

            `"postalCode" : "STRING",`

            `"addressLocality" : "STRING",`

            `"codeInsee" : "STRING",`

            `"streetAddress" : "STRING",`

        `"addressCountry" : "STRING",`

    `"regionName": "Nord-Pas-de-Calais-Picardie",`

    `"depName": "NORD"`

    `},`
    `addresses : [`
        `"address"`
        `],`
    `"geo" : {`
        `"latitude" : "FLOAT",`
        `"longitude" : "FLOAT",`
        `"@type": "GeoCoordinates",`
    `},`
    `geoPosition": {`
        `"type": "Point",`
        `"coordinates": [ `
           `"latitude -> FLOAT",`
           `"longitude -> FLOAT"`
            `]`
`},`
    `"description" : "STRING",`
    `"shortDescription" : "STRING",`
    `"url" : "STRING",`
    `"image" : "STRING",`
    `"urlFacebook" : "STRING",`
    `"urlTwitter" : "STRING",`
    `"source" : {`
        `"id" : "STRING",`
        `"url" : "STRING",`
        `"key" : "STRING",`
        `keys": [ `
            `"STRING"`

    `],`

    `"insertOrign": "STRING",`

        `"update" : "DATETIME"`
    `},`
    `"tags" : [ `
        `"STRING"`
    `],`
    `"telephone" : {`
        `"fixe" : [ `
            `"STRING"`
        `],`
        `"mobile" : [ `
            `"STRING"`
        `],`
        `"fax" : [ `
            `"STRING"`
        `]`
    `},`
    `"contacts" : [ `
        `{`
            `"name" : "STRING",`
            `"role" : "STRING",`
            `"telephone" : [ `
                `"STRING"`
            `],`
            `"email" : "STRING"`
        `}`
    `],`
     `"preferences" : {`
        `"isOpenData" : "BOOLEAN",`
        `"isOpenEdition" : "BOOLEAN",`
    `},`
    `"state" : "STRING",`
    `"profilImageUrl" : "STRING",`
    `"profilThumbImageUrl" : "STRING",`
    `"profilMarkerImageUrl" : "STRING",`
    `"profilMediumImageUrl" : "STRING",`
    `"modified" : "ISODate",`
    `"updated" :"INT",`
    `"links" : {`
        `"members" : {`
            `},`
        `"events" : {`
            `},`
        `"projects" : {`
            `},`
         `"memberOf" : {`
            `},`
            `"needs" : {`
            `}, `
            `"follows" : {`
            `},`
    `},`
    `"modifiedByBatch" : [ `
        `{`
            `"NameBatch" : "ISODate"`
        `}`
    `]`
    `"creator" : "STRING",`
    `"created" : "INT"`
    
`}`
