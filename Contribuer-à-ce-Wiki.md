Ce wiki est sur [le repository Github de CO2](https://github.com/pixelhumain/co2/wiki) et il est cloné quotidiennement sur [wiki.communecter.org](https://wiki.communecter.org/).

Un script automatique ([[Gitbook à partir de GitHub Wiki]]) converti le Wiki de Github vers un format interprété par [Gitbook](https://github.com/GitbookIO/gitbook).

# Consignes importantes

L'édition de ce wiki se fait sur [Github](https://github.com/pixelhumain/co2/wiki).

**Le sommaire dans la barre latérale de droite doit contenir L'ENSEMBLE des pages du wiki sous forme de \[\[liens internes\]\] sans modification de majuscules ou minuscules par rapport au nom du fichier**. Au pire, mettre les liens à la fin du sommaire dans "Autres" sinon la page ne sera pas clonée. [Il ne doit pas contenir de liens externes](https://github.com/GitbookIO/gitbook/issues/300).

Le nom des pages du wiki ne doit pas contenir de caractères spéciaux comme "?" ou "(" par exemple.

Dans l'ensemble du wiki, les liens internes doivent toujours être notés \[\[Nom de la page\]\] et jamais \[Nom de la page\](https://github.com/pixelhumain/co2/wiki/Nom-de-la-page) !

En cas de modification de pages ou de liens internes, mettre à jour manuellement [wiki.communecter.org](https://wiki.communecter.org/) en lançant le script sur [cette page](https://wiki.communecter.org/generate-gitbook-from-github.php) (le chargement prendra plusieurs dizaines de secondes, patience !).