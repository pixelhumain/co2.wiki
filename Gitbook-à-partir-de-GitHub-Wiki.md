> Générer un GitBook automatiquement à partir du wiki de github
> Avec un cron, remettre à jour le gitbook à partir du wiki de github + un script pour faire les conversions nécessaires

Commencer par lire la page "[[Contribuer à ce Wiki]]"

Si besoin : [Aide sur la génération de Gitbook](https://toolchain.gitbook.com)

```
su web
cd /var/www/wiki.communecter.org
git clone https://github.com/pixelhumain/co2.wiki.git
npm install gitbook-cli
gitbook init
```

Créer un fichier /var/www/wiki.communecter.org/book.json contenant :
```
{ 
  "gitbook": "2.x.x",
  "language": "fr",
  "title": "Wiki Communecter",
  "author": "Pixel Humain",
  "structure": { 
  	"readme": "README-auto-generated.md",
    "summary": "SUMMARY-auto-generated.md"
  } 
}
```

Créer un fichier /var/www/wiki.communecter.org/generate-gitbook-from-github.php contenant (vérifier la valeur des variables) :

```php
$version = "0.1";
$bookPath = "/home/web/www/wiki.communecter.org";
$githubWikiUrl = "https://github.com/pixelhumain/co2.wiki.git";
$githubWikiName = "co2.wiki";

if ($_SERVER["DOCUMENT_ROOT"] != '') // c'est que le script est appelé par un navigateur
	$bookPath = str_ireplace("/_book", "", $_SERVER["DOCUMENT_ROOT"]);

function readContent ($fileName) {
	$handle = fopen($fileName, "r");
	$content = fread($handle, filesize($fileName));
	fclose($handle);
	return $content;
}

function writeContent ($fileName, $content) {
	$fp = fopen($fileName, 'w');
	fwrite($fp, $content);
	fclose($fp);
}

function convertSyntax ($content, $isSummary = false) {
	$contentArray = explode('[[', $content);
	$newContent = $contentArray[0];
	for ($i=1; $i < (count($contentArray)); $i++) {
		$valueArray = explode(']]', $contentArray[$i]);
		$newContent .= "[".$valueArray[0]."](co2.wiki/".str_ireplace(" ", "-", $valueArray[0]);
		if ($isSummary)
			$newContent .= ".md)";
		else
			$newContent .= ".html)";
		$newContent .= $valueArray[1];
	}

	if ($isSummary) {
		$newContent = str_ireplace("* [", "    * [", $newContent);
		$newContent = str_ireplace('
######', "$$$", $newContent);
		$newContent = str_ireplace('
#####', "$$$", $newContent);
		$newContent = str_ireplace('
####', "$$$", $newContent);
		$newContent = str_ireplace('
###', "$$$", $newContent);
		$newContent = str_ireplace('
##', "$$$", $newContent);
		$newContent = str_ireplace('
#', "$$$", $newContent);

		$contentArray = explode('$$$', $newContent);
		$newContent = '# Sommaire

'.$contentArray[0];
		for ($i=1; $i < (count($contentArray)); $i++) {
			$value = $contentArray[$i];
			if (strpos($value, '[') < strpos($value, '*'))
				$newContent .= '* '.strstr($value,'[');
			else
				$newContent .= '*'.$value;
		}
	}

	return $newContent;
}

system("git -C ".$bookPath."/co2.wiki pull");
$content = convertSyntax(readContent($bookPath."/".$githubWikiName."/_Sidebar.md"), true);
writeContent ($bookPath."/SUMMARY-auto-generated.md", $content);
$content = convertSyntax(readContent($bookPath."/".$githubWikiName."/Home.md"));
writeContent ($bookPath."/README-auto-generated.md", $content);

?>

<!DOCTYPE html>
<html class="client-nojs" lang="fr" dir="ltr">
<head>
<meta charset="UTF-8"/>
<title>Script de clonage du Wiki</title>
<h1>Terminé ! Le Gitbook et le manuel en PDF on bien été générés à partir de Github.</h1>
<br /><br />
<h2>IMPORTANT :</h2>
<b>Maintenant, allez sur <a href="/">le Wiki généré</a> pour vérifier que fonctionne bien, notamment les liens ou les pages que vous auriez modifié ou ajouté.</b>
<br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br />

<?php
system("gitbook build ".$bookPath."; gitbook pdf ".$bookPath." ".$bookPath."/_book/communecter-manual.pdf");
?>

</head>
</html>
```

# Apache

```
DocumentRoot /var/www/wiki.communecter.org/_book
```

# Automatisation

`crontab -e` :
15 3  * *  * php /var/www/wiki.communecter.org/generate-gitbook-from-github.php