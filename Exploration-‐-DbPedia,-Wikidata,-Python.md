# Premier pas : Wikidata, python, dbpedia
Lors de mes premières recherches, je souhaitais récupérer les nationalités des joueurs de ma liste depuis dbpedia. En effet, dbpedia regroupant les données trouvable dans les infoboxs, je pensais qu'il était possible de récupérer les nationalités grâce à un dbo:nationality. Après vérification, j'ai compris que ce dbo n'existait pas. J'ai donc réfléchis à une alternative mixant dbpedia, wikidata et python. Très vite après avoir commencé, j'ai compris que cela n'allait pas être optimisé et j'ai donc décidé de simplement récupérer les nationalités sportives des joueurs depuis wikidata. Malgré tout, je me suis dis que créer un script permettant de faire ce travail était une bonne porte d'entrée pour améliorer ma compréhension de cet univers. J'ai donc continué mon programme et, bien qu'il ne soit pas recommandé de l'utiliser, je vais le documenter ici.
## Réflexion & Prérequis
Tout d'abord, j'ai dû me demander ce dont j'allais avoir besoin et comment je programmerais cela :
* Une librairie python pour faire des requêtes Sparql depuis mon ide, j'ai donc utilisé SparqlWrapper
* Une requêtes Sparql contactant dbpedia et retournant les URI des joueurs de ma liste
* Une requêtes Sparql contactant dbpedia me retournant l'identifiant wikidata de mes joueurs
* Une requêtes Sparql me retournant la nationalité sportive des joueurs de ma liste
## Environnement de développement
Je souhaitais utiliser comme interpréteur python miniconda3, visual studio code comme éditeur de code ainsi que SparqlWrapper comme librairie. 
### Installation de SparqlWrapper
Utiliser le terminal de miniconda et activer notre environnement (cela permet d'installer notre librairie uniquement dans le cadre de ce projet)
> `pip install sparqlwrapper`
### Configuration VSCode
Pour programmer en python dans VSCode, il nous faut d'abord installer l'extension officiel python puis configurer notre interpréteur. Pour configurer l'interpréteur : File > Preferences > Settings puis rechercher python dans la bar de recherche.

![image](https://github.com/dorianlxh/footballeurs/assets/161304125/5082adec-76cc-448b-b85b-c6dc77fca413)

Mettre le chemin de notre interpréteur python se trouvant dans notre environnement miniconda.

![image](https://github.com/dorianlxh/footballeurs/assets/161304125/2fc7c445-aeec-479c-b693-fc507ca1f5f4)

Indiquer le chemin de l'exécutable.

## Récupération URi DBpedia
### Code

![image](https://github.com/dorianlxh/footballeurs/assets/161304125/24956563-7d2a-43a7-a04e-22e3faee0a6d)

### Résultat

![image](https://github.com/dorianlxh/footballeurs/assets/161304125/5d639d86-b634-4f62-a2ee-d8d5de325fb4)


## Récupération identifiant wikidata
Ici, nous ferons une boucle tant que pour remplacer le dbr de notre requête par un uri de notre liste. Évidemment, cela n'est pas DU TOUT optimisé dans le cas d'une grosse liste (300 éléments dans la liste = 300 requêtes) donc pour le test j'ai créé une liste avec uniquement deux éléments.
### Code

![image](https://github.com/dorianlxh/footballeurs/assets/161304125/1f579dfe-cdf7-4947-a22f-5756dfe484fc)

### Résultat
![image](https://github.com/dorianlxh/footballeurs/assets/161304125/299325db-3774-4d16-8ad0-cdfac8580fb5)
