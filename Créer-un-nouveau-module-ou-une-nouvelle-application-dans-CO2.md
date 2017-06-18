# Définition

Il existe 2 types de modules :
- les modules indépendants, qui sont un projet à part entière ([listés sur Github](https://github.com/pixelhumain/))
- les modules faisant partie de CO2 (en quelque sorte un sous module de CO2) qui sont généralement des sous pages de communecter appelées en ajax et s'insérant dans une section de la page principale

CO2 permet aussi de créer une application, qui est une page principale à part entière, c'est à dire en principe une page qui va apparaître dans le menu principal au côté de "recherche, annonce, agenda, live".




# Créer un module dans CO2



## Créer un nouveau controller dans le CitizenToolKit

Créer le dossier /modules/citizenToolKit/controllers/nomDuModule
Ce dossier contiendra l'ensemble de la logique métier.

Créer les classes dont vous avez besoin.
Par exemple, la classe de base est le fichier "/modules/citizenToolKit/controllers/nomDuModule/IndexAction.php" et contient par exemple :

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

Créer les autres classes de la même manière : "/modules/citizenToolKit/controllers/nomDuModule/AutreAction.php"



## Créer un nouveau controller dans le module CO2 

Créer le fichier /modules/co2/controllers/nomDuModule.php et le remplir comme dans l'exemple suivant (remplacer nomDuModule) : 

``` 
<?php
class NomDuModuleController extends CommunecterController {
  protected function beforeAction($action) {
      return parent::beforeAction($action);
  }

  public function actions()
  {
    return array(
      'index'           => 'citizenToolKit.controllers.nomDuModule.IndexAction',
      'autre'       => 'citizenToolKit.controllers.nomDuModule.AutreAction'
    );
  }
}
?>
```

L'array retourné par la fonction fonction actions() contient l'essemble des pages qui seront traitées par les classes précédemment créées du module CitizenToolKit.



## Créer les liens vers les actions

Dans /modules/co2/components/CommunecterController.php, il faut créer les liens vers les actions (qui afficheront les sous pages) dans l'array $pages :

```
"nomdumodule" => array(
  "index"   => array("href" => "/ph/communecter/nomdumodule/index", "public" => true),
  "autre"   => array("href" => "/ph/communecter/nomdumodule/autre", "public" => true)
),
```



## Créer la vue 

Elle est appelée par le contrôleur pour gérer l'affichage (code HTML, CSS, JS).

Créer le dossier /modules/co2/views/nomdumodule puis fichiers nommés en fonction du nom des actions :
- /modules/co2/views/nomdumodule/index.php
- /modules/co2/views/nomdumodule/autre.php




# Créer une nouvelle application dans CO2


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
"nomdumodule" => array(
  "index"   => array("href" => "/ph/communecter/app/nomdelapplication", "public" => true),
  "autre"   => array("href" => "/ph/communecter/app/nomdelapplication", "public" => true)
),
```


## Créer l'URL qui affichera l'application sous forme de page

Dans le fichier /modules/co2/config/CO2/params.json, il faut ajouter votre application en suivant l'exemple suivant : 

Il convient bien évidemment de remplacer "#nomdelapplication" par le nom de votre application, les titres ect ...
Pour l'icône, choisir un nom parmi cette liste : http://fontawesome.io/icons/

Important : ne pas oublier de mettre un "hash" correct type "#app.nomdelapplication", c'est celà qui va pointer votre module vers la bonne page.

```
"#nomdelapplication": {
            "inMenu" : true, 
            "useHeader" : true, 
            "open" : true, 
            "subdomain" : "nomdelapplication", 
            "subdomainName" : "Nomdelapplication",
            "hash" : "#app.nomdelapplication",
            "icon" : "nomDeLIconeFontawesome", 
            "mainTitle" : "Nom du module",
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



## Accéder à votre application 

Bravo ! Maintenant vous n'avez plus qu'à accéder à votre application grâce à l'url suivante : 

` http://127.0.0.1/ph/co2#nomdelapplication `
