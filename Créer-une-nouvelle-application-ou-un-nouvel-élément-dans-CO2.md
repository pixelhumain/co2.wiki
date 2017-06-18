# Définition

Il existe 3 types de "modules" dans le projet PixelHumain :
- les **modules** principaux, qui sont des sous projets [listés sur Github](https://github.com/pixelhumain/)) : pas traités dans ce tuto
- les **applications**, qui sont des pages principales à part entière dans CO2, c'est à dire en principe des sous pages qui vont apparaître dans le menu principal au côté de "recherche, annonce, agenda, live".
- les **éléments** qui sont généralement des sous pages appelées en ajax et s'insérant dans une section de la page principale




# Créer une nouvelle application dans CO2


## Créer un nouveau controller dans le module CitizenToolKit

Créer le fichier /modules/citizenToolKit/controllers/app/NomdelapplicationAction.php" qui contient par exemple :

```
<?php
class NomdelapplicationAction extends CAction
{
    public function run( $type=null, $id= null, $isAdmin=null )
    {
      $paramOne = "test1";
      $paramTwo = "test2";
  $params = array("paramOne" => $paramOne,  
      "paramTwo" => $paramTwo);
  if(Yii::app()->request->isAjaxRequest)
    echo $controller->renderPartial("index", $params,true);
  else
      $controller->render( "index" , $params );
    }
}
```


## Créer un nouveau modèle dans le module CitizenToolKit (si besoin)

Créer le fichier /modules/citizenToolKit/models/Nomdelapplication.php

``` 
<?php 
class Nomdelapplication {

  const COLLECTION = "nomdelelement";
  const CONTROLLER = "nomdelelement";
  const ICON = "fa-rss";
  const COLOR = "#F9B21A";

  public static function nomdelafonction() {
  }

}
``` 


## Ajouter une nouvelle fonction dans le fichier AppController.php du module CO2 

Ouvrir le fichier /modules/co2/controllers/AppController.php et rajouter par exemple : 

``` 
  public function actionNomdelapplication(){
    CO2Stat::incNbLoad("co2-nomdelapplication");
    echo $this->renderPartial("nomdelapplication", array(), true);
  }
```

L'array retourné par la fonction fonction actions() contient l'essemble des pages qui seront traitées par les classes précédemment créées dans le module CitizenToolKit.



## Créer les liens vers les actions

Dans /modules/co2/components/CommunecterController.php, il faut ajouter votre lien dans l'array "app" : 
(l'array app se situe environ à la ligne 460 du fichier)

```
"app" => array(
      "interoperability"  => array('href' => "/ph/communecter/app/interoperability",   "public" => false),
), 
```

## Créer les liens vers les actions

Dans /modules/co2/components/CommunecterController.php, il faut créer les liens vers les actions (qui afficheront les pages) dans l'array $pages[$app] (après ```app" => array(``` ) :

```
"nomdelapplication" => array(
  "index"   => array("href" => "/ph/communecter/app/nomdelapplication", "public" => true),
  "autre"   => array("href" => "/ph/communecter/app/nomdelapplication", "public" => true)
),
```


## Activer l'application en créant l'URL qui l'affichera sous forme de page

Dans le fichier /modules/co2/config/CO2/params.json, il faut ajouter votre application en suivant l'exemple suivant : 

Il convient bien évidemment de remplacer "#nomdelapplication" par le nom de votre application, les titres ect ...
Pour l'icône, choisir un nom parmi cette liste : http://fontawesome.io/icons/

Important : ne pas oublier de mettre un "hash" correct type "#app.nomdelapplication", c'est celà que va pointer votre application vers la bonne page.

```
"#nomdelapplication": {
            "inMenu" : true, 
            "useHeader" : true, 
            "open" : true, 
            "subdomain" : "nomdelapplication", 
            "subdomainName" : "Nomdelapplication",
            "hash" : "#app.nomdelapplication",
            "icon" : "nomDeLIconeFontawesome", 
            "mainTitle" : "Nom de l'application",
            "placeholderMainSearch" : "Rechercher dans ..."
        }, 
```

## Création d'une action dans AppController

Dans le fichier /modules/co2/controllers/AppController.php il faut ajouter une nouvelle fonction en suivant l'exemple suivant : 

```
public function actionNomdelapplication(){
    CO2Stat::incNbLoad("co2-nomdelapplication");
    echo $this->renderPartial("nomdelapplication", array(), true);
} 

```

Le renderPartial va afficher la vue (nomdelapplication.php) que l'on va réaliser dans l'étape suivante.



## Créer la vue 

Elle est appelée par le contrôleur pour gérer l'affichage (code HTML, CSS, JS).

Créer le fichier /modules/co2/views/app/nomdelapplication.php

On peut inclure le code d'une autre vue en utilisant $this->renderPartial



## Accéder à votre application 

Bravo ! Maintenant vous n'avez plus qu'à accéder à votre application grâce à l'url suivante : 

` http://127.0.0.1/ph/co2#nomdelapplication `



# Créer un nouvel élément dans CO2

## Créer un nouveau controller dans le module CitizenToolKit

Créer le dossier /modules/citizenToolKit/controllers/nomdelelement
Ce dossier contiendra l'ensemble de la logique métier.

Créer les classes dont vous avez besoin.
Par exemple, la classe de base est le fichier "/modules/citizenToolKit/controllers/nomdelelement/IndexAction.php" et contient par exemple :

```
<?php
class IndexAction extends CAction
{
    public function run( $type=null, $id= null, $isAdmin=null )
    {
      $paramOne = "test1";
      $paramTwo = "test2";
  $params = array("paramOne" => $paramOne,  
      "paramTwo" => $paramTwo);
  if(Yii::app()->request->isAjaxRequest)
    echo $controller->renderPartial("index", $params,true);
  else
      $controller->render( "index" , $params );
    }
}
```

Créer les autres classes de la même manière : "/modules/citizenToolKit/controllers/nomdelelement/AutreAction.php"


## Créer un nouveau modèle dans le module CitizenToolKit

Créer le fichier /modules/citizenToolKit/models/nomdelelement.php

<?php 
class Nomdelelement {

  const COLLECTION = "nomdelelement";
  const CONTROLLER = "nomdelelement";
  const ICON = "fa-rss";
  const COLOR = "#F9B21A";

  public static function nomdelafonction() {
  }

}



## Créer un nouveau controller dans le module CO2 

Créer le fichier /modules/co2/controllers/NomdelelementController.php et le remplir comme dans l'exemple suivant : 

``` 
<?php
class NomdelelementController extends CommunecterController {
  protected function beforeAction($action) {
      return parent::beforeAction($action);
  }

  public function actions()
  {
    return array(
      'index'           => 'citizenToolKit.controllers.nomdelelement.IndexAction',
      'autre'       => 'citizenToolKit.controllers.nomdelelement.AutreAction'
    );
  }
}
?>
```

L'array retourné par la fonction fonction actions() contient l'essemble des pages qui seront traitées par les classes précédemment créées dans le module CitizenToolKit.



## Créer les liens vers les actions

Dans /modules/co2/components/CommunecterController.php, il faut créer les liens vers les actions (qui afficheront les sous pages) dans l'array $pages :

```
"nomdelelement" => array(
  "index"   => array("href" => "/ph/communecter/nomdelelement/index", "public" => true),
  "autre"   => array("href" => "/ph/communecter/nomdelelement/autre", "public" => true)
),
```



## Créer la vue 

Elle est appelée par le contrôleur pour gérer l'affichage (code HTML, CSS, JS).

Créer le dossier /modules/co2/views/nomdelelement puis fichiers nommés en fonction du nom des actions :
- /modules/co2/views/nomdelelement/index.php
- /modules/co2/views/nomdelelement/autre.php