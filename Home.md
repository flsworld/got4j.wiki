
<!-- Output copied to clipboard! -->

<!-- Output copied to clipboard! -->

<!-----

You have some errors, warnings, or alerts. If you are using reckless mode, turn it off to see inline alerts.
* ERRORs: 0
* WARNINGs: 1
* ALERTS: 22

Conversion time: 5.515 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β33
* Tue May 24 2022 00:30:06 GMT-0700 (PDT)
* Source doc: Rapport got4j - NFE-204
* Tables are currently converted to HTML tables.

WARNING:
Inline drawings not supported: look for ">>>>>  gd2md-html alert:  inline drawings..." in output.

* This document has images: check for >>>>>  gd2md-html alert:  inline image link in generated source and store images to your server. NOTE: Images in exported zip file from Google Docs may not appear in  the same order as they do in your doc. Please check the images!


WARNING:
You have 3 H1 headings. You may want to use the "H1 -> H2" option to demote all headings by one level.

----->


<p style="color: red; font-weight: bold">>>>>>  gd2md-html alert:  ERRORs: 0; WARNINGs: 2; ALERTS: 22.</p>
<ul style="color: red; font-weight: bold"><li>See top comment block for details on ERRORs and WARNINGs. <li>In the converted Markdown or HTML, search for inline alerts that start with >>>>>  gd2md-html alert:  for specific instances that need correction.</ul>

<p style="color: red; font-weight: bold">Links to alert messages:</p><a href="#gdcalert1">alert1</a>
<a href="#gdcalert2">alert2</a>
<a href="#gdcalert3">alert3</a>
<a href="#gdcalert4">alert4</a>
<a href="#gdcalert5">alert5</a>
<a href="#gdcalert6">alert6</a>
<a href="#gdcalert7">alert7</a>
<a href="#gdcalert8">alert8</a>
<a href="#gdcalert9">alert9</a>
<a href="#gdcalert10">alert10</a>
<a href="#gdcalert11">alert11</a>
<a href="#gdcalert12">alert12</a>
<a href="#gdcalert13">alert13</a>
<a href="#gdcalert14">alert14</a>
<a href="#gdcalert15">alert15</a>
<a href="#gdcalert16">alert16</a>
<a href="#gdcalert17">alert17</a>
<a href="#gdcalert18">alert18</a>
<a href="#gdcalert19">alert19</a>
<a href="#gdcalert20">alert20</a>
<a href="#gdcalert21">alert21</a>
<a href="#gdcalert22">alert22</a>

<p style="color: red; font-weight: bold">>>>>> PLEASE check and correct alert issues and delete this message and the inline alerts.<hr></p>


**CONSERVATOIRE NATIONAL DES ARTS ET MÉTIERS**

**_______**

**Rapport présenté en vue d'obtenir**

**l’UE « Bases de données documentaires et distribuées »**

**Spécialité : INFORMATIQUE**

**par**

**Frédéric Sautot**

**Game of Thrones, vue par Neo4j **

**	**

**	CORRECTEUR : P. Rigaux**

** **



**	**


    **Introduction**

Depuis les années 70 et la naissance des SGBD, la représentation tabulaire des données était quasiment incontestée, ceci grâce à la fiabilité de ses mécanismes de transaction et à la clarté de ses préceptes d'arbitrage entre cohérence des données et temps de réponse. Les données sont structurées dans des tables. Les colonnes de ses tables comportent des types de données fixes. 

Depuis s'est produit un boom de la création de données, qui fusent de tout côté dans des échanges massifs. Chaque sonde, système, outil crée de la donnée. Les expérimentations s’envolent, le Big Data plane comme un nuage sur nos têtes. 

Pour obtenir de meilleures performances, il est possible de casser le schéma relationnel en appliquant la dénormalisation. Cette approche réduit le nombre de jointures nécessaires mais casse l’intégrité des données de la base relationnelle. 

Avec cette explosion de données et les besoins de performances qui en découlent, de nouveaux systèmes ont vu le jour : les bases NoSQL. Quatre familles majeures sont répertoriées aujourd’hui. Dans ce papier, nous allons nous rapprocher de l’une d’entre elles, les bases orientées graphe. 

L’envie de satisfaire des besoins où la base de données se rapproche le plus possible du domaine d’étude, avec un modèle de données très expressif, était au cœur de l’arrivée de ces bases. En effet, la représentation des données en graphique facilite la lecture de données complexes. Neo4j est l’une de ces bases. Il y a aujourd’hui moult concurrents mais si vous pensez base orientée graph, le premier mot qui vient à la bouche est Neo4j : l’élu. 

Pour l’anecdote, le nom n’a rien à voir avec Matrix. Le 4 provient du fait qu’il s’agit de la quatrième version de la base qui a été mise en production. Neo4j a été développé en Suède, le “j” est celui de “jätteträd” : arbre gigantesque. Malgré ce nom, Neo4j permet de créer aussi des structures circulaires. Il évoque surtout la gigantesque taille des structures de données connectées qu'on peut stocker. Quant au préfixe “Neo”, il s’agit d’un hommage à l'artiste pop Suédois Linus Ingelsbo surnommé Neo. 

Il est très difficile de passer à côté de la série phénomène Game of Thrones. Issue des livres éponymes, cette série s’est achevée en 2018 avec un succès retentissant et des anecdotes à n’en plus finir. J’ai profité des nombreux jeux de données mis à disposition par la communauté des fans pour servir de domaine d’étude.  

Dans ce qui suit, nous allons voir comment exploiter un jeu de données dans Neo4j. La syntaxe utilisée pour interroger cette base est brièvement rappelée. Parce que le cluster Neo4j doit beaucoup à Raft, nous expliciterons les principes de réplications de ce consensus. La dernière partie se consacre à mettre en avant certains bénéfices de l’usage de Neo4j.




[TOC]





# 
    Interrogation des données


## Préparation des données

Pour souligner les avantages d’une base graphique, le choix de la source d’information s’avère essentiel. Plus il y aura de connexions entre les données, plus nous pourrons solliciter la puissance des structures en arbre. Les données seront plus facilement visualisables. De plus, la théorie des graphes dispose de nombreux algorithmes pour le parcours d’un arbre ou la recherche du plus court chemin, et bien d’autres encore. 


### Source d’information

En 2018 s’achevait l’ultime saison de Game of Thrones sur HBO. Face à l’excitation autour de la dernière saison et l’explosion du nombre de fans, une multitude de jeux de données ont été mis à disposition du grand public. 

L’étude que j’ai menée tient sa source de _mathbeveridge _[https://github.com/mathbeveridge/asoiaf](https://github.com/mathbeveridge/asoiaf). Les données sont disponibles au format CSV. Chaque ligne correspond à une interaction entre 2 protagonistes. Une interaction est comptabilisée dès lors que les noms de 2 personnages apparaissent dans un intervalle de 15 mots dans un des livres.

Le jeu de données est suffisamment large pour mettre en valeur les fondamentaux de Neo4j. Néanmoins, il ne possède que des relations point à point de même nature. 


###  \
Docker

Fort de mon expérience de Docker en cours, j'ai  naturellement choisi de monter mon propre container Neo4j. Outre l’économie de ressources sur la machine hôte par rapport au déploiement d’un vrai serveur, cela permet de déployer en une fraction de seconde. Ce rapport ne prévoit pas d’expliciter la procédure du build d’une version de production. 

Après avoir procédé à l’installation de Docker, regardons la création du container. Docker Hub est une plate-forme qui regroupe et met à disposition des images provenant de vendeurs de logiciels, de logiciels open-source ou de la communauté. Neo4j possède une image officielle sur Docker Hub. Elle est utilisée dans ce projet comme  suit :



<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image1.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image1.png "image_tooltip")
Figure 1 : Lancement d’un container Neo4j

Le _docker run _de la figure 1 permet d’instancier une image Neo4j. Les options importantes passées à la commande sont : 



* -p publish, pour binder les ports du container avec les ports de la machine Docker et ainsi rendre accessible le container depuis l’extérieur
* -v volume, pour lier chacun des répertoires du container avec le répertoire _$HOME/neo4j/data _correspondant à celui de la machine hôte


### Import des données



<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image2.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image2.png "image_tooltip")


Figure 2 : Chargement des données dans la base

Il est temps de charger les données dans la base à l’aide de Cypher, le langage permettant de requêter Neo4j. Explicitons cette requête :



* le fichier contenant les données est contenu dans le répertoire _$HOME/neo4j/import _qui a été mappé sur le répertoire utilisé pour l’import au sein du container.
* _merge _est une clause Cypher qui a la particularité de créer une relation ou un nœud s’il n’existe pas. Sinon, le système enrichit l’existant avec les nouvelles données à insérer. 

    Dans notre cas, nous allons créer un nœud pour chaque source et target de l’entité _Character_. Dans un souci de performance et de cohérence, j’ai ajouté  au préalable une contrainte d’unicité sur le nom de chaque personnage. Cette contrainte n’est pas mise en valeur ici. 

* pour chaque relation créée deux propriétés sont introduites: le poids et le type d’interaction entre deux personnages


## Cypher

Après cette courte mise en bouche s’ensuit une présentation de _Cypher_. 

Cypher est le langage utilisé aussi bien pour requêter une base neo4j (opérations _CRUD_) que pour ajouter des contraintes ou index, ou administrer le système de gestion de base de données. Son langage est inspiré du SQL. Beaucoup de mécanismes ont été repris des bonnes pratiques utilisées dans d’autres langages. Ceci afin d’établir un langage simple et efficace dans la formulation des requêtes. La volonté des créateurs étant que l’utilisateur n’aie pas à retenir une syntaxe lourde afin d’exprimer son besoin.


### Select or insert

Revenons sur les requêtes utilisée en amont : 


```
merge (src:Character {name:row.Source})
```


Cette requête permet de créer, s’il n’existe pas, un nœud avec le label _Character _et dont la valeur de la propriété _name _(qui est d’ailleurs son identifiant) correspond à la valeur dans la colonne _Source _du fichier CSV contenant les données.

La création d’un nœud s’effectue à l’aide de parenthèses. Les propriétés sont encapsulées dans des accolades.


```
merge (src)-[r:INTERACTS]->(tgt)
```


Cette requête crée une relation entre deux nœuds. La syntaxe retenue pour construire une relation est plutôt remarquable en termes visuels. Une relation possède un sens et on distingue aisément les nœuds liés par la relation. 


### Patterns

Les patterns sont largement utilisés dans Cypher. Un pattern sert soit à établir, soit à retourner le résultat d’une structure identifiée. On peut les retrouver pour requêter le graph et retourner toutes les correspondances dans différents cas qui ne seront pas tous présentés.


#### Noeuds liés 


```
(x)->()<-(y)
```


Il n’est pas nécessaire de nommer un nœud. Dans ce cas, si x et y ne sont pas utilisés pour la suite et que l’on recherche juste un noeud avec deux relations entrantes, la requête suivante est préférable 


```
()->()<-() 
```


Une série de nœuds connectés par des relations est appelée _path._


#### Labels

Un label est le descripteur qui caractérise un nœud. Dans le cas d’une relation, on parle de _type de relation. _Un label permet donc de segmenter un ensemble. Un nœud peut posséder un ou plusieurs labels comme dans notre exemple. Dans notre cas d’étude, nous avons le label _Character _pour identifier les personnages de la saga. Un label _Kind_ ou _Wicked _aurait pu être introduit et chaîné avec le label _Character_. 

Le pattern utilisé dans une requête MATCH serait alors


```
(c1:Character:Kind)->(c2:Character:Wicked)
```



#### Propriétés

Les propriétés sont l’équivalent des attributs en langage objet : ils définissent le nœud ou la relation. Ce sont des pairs attributs-valeurs que l’on injecte dans des accolades d’un nœud ou d’une relation.

Avec un peu d’imagination, un pattern pourrait être


```
()-[{type: "kiss"}]->(c:Character {name: "Cersei"})
```


afin de mettre en valeur les personnages qui ont embrassé Cersei.


#### Relations

Il est également possible d’utiliser les patterns pour spécifier quel type de relation on souhaite requêter. Prenons le cas simple de notre étude


```
(c1)-[r:INTERACTS]-(c2)
```


Notons qu’il n’y a pas de flèche pour indiquer le sens de la relation. Cela signifie que l’on se fiche du sens. Une relation n’est définie que par un et un seul type de relation.


## Exploitation du jeu de données

Fort de ce savoir, tâchons d’en savoir plus à Westeros. Qui a le bras le plus long ? 

Faisons chauffer la machine un peu et intéressons nous au résultat de la requête


```
MATCH (c1)-[r:INTERACTS]->(c2)
RETURN c2, COUNT(r), COLLECT(c1) as characters
ORDER BY SIZE(characters) DESC LIMIT 10
```


La requête nous rapporte pour chaque personnage cible, le nombre de relations comptabilisées et tous les personnages à l’origine de l’ “interaction”. 

Voici la réponse dans sa représentation graphique



<p id="gdcalert3" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image3.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert4">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image3.png "image_tooltip")


On n’y comprend pas grand chose. Cela provient surement du fait que l’on interroge pratiquement tout le graph en entier. Dans le résultat de la requête, on demande la liste de tous les nœuds en interaction !

Neo4j propose d’autres représentations de la réponse. Voici ce que la version texte affiche



<p id="gdcalert4" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image4.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert5">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image4.png "image_tooltip")


Stannis est deuxième avec 78 interactions !

En appliquant une légère modification de la requête, nous obtenons :


```
MATCH (c1)-[r:INTERACTS]-(c2)
RETURN c2, COUNT(r)
ORDER BY COUNT(r) DESC LIMIT 10
```


Désormais, le sens de la relation est sans importance. Nous nous limitons aux dix premiers résultats pour faciliter la lecture. Les résultats sont les suivants :



<p id="gdcalert5" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image5.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert6">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image5.png "image_tooltip")




<p id="gdcalert6" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image6.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert7">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image6.png "image_tooltip")


La version texte présente désormais Jon Snow en 2<sup>e</sup> position alors que Stannis est 4<sup>e</sup> avec 89 _relations_. En abandonnant le sens de la relation dans la requête, Stannis gagne 11 relations dans le résultat.


# Passage à l’échelle

Neo4j a été développé pour pouvoir opérer à grande échelle. Les problématiques de disponibilité, reprise sur panne, sûreté des données ont été le fruit de discussions qui ont conduit à la naissance du _Causal Cluster. _Le causal cluster est le cluster de Neo4j. Ses caractéristiques majeures seront présentées dans ce chapitre.

A l’instar des bases de données clé-valeurs, orientées documents ou colonnes, Neo4j possède son mécanisme de réplications. Il existe plusieurs _consistency models _comme le _strict_ ou _sequential consistency._ Cependant, Neo4j a opté pour le _causal consistency_ comme stratégie de réplication. Nous verrons plus loin ce que cela signifie. 

Avant de présenter les caractéristiques du cluster Neo4j, rappelons malheureusement que les fonctionnalités de clustering ne sont disponibles que dans l’_Enterprise Edition_. La présentation de l’architecture sera limitée et ne pourra faire preuve de démonstration. 

La documentation précise que le causal cluster procure trois fonctionnalités majeures : 



* sécurité des données
* passage à l’échelle
* causal consistency



<p id="gdcalert7" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image7.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert8">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image7.png "image_tooltip")


_Schématisation du Causal Cluster_

Les paragraphes suivants expliquent et détaillent les rôles et implications de chacun des acteurs du cluster. Quels principes sont mis en œuvre ? Quelle topologie de cluster sont disponibles ? 


## Raft, le radeau prometteur

Les créateurs de Neo4j n'avaient pas l’intention de ré-inventer la roue. Ils se sont basés sur des logiques existantes. Au départ, il y avait deux candidats : Raft et Paxos. Raft est apparu après Paxos, principalement pour simplifier ce dernier jugé trop complexe par la communauté. De ce fait, le consensus Raft a été retenu pour implémenter le causal cluster. Pour information, le terme consensus désigne le fait de trouver un accord entre les différents nœuds d’un système, en présence de processus défaillants dans une architecture distribuée.


### Raft, avec des mots simples

Quand une application cliente désire s’entretenir avec un unique serveur, les lectures et écritures sont triviales. En revanche, en cas de multiples serveurs derrière l’application, un ordre doit être établi pour que les bonnes informations circulent, spécifiquement en cas de défaillance. Un consensus doit opérer. C’est là que Raft intervient. 

Le but de Raft est de garder les logs des différentes machines du cluster cohérent les uns avec les autres. Pour se faire, Raft travaille au quorum : tout fonctionne à la majorité.


#### La campagne électorale 

Un nœud peut-être follower, candidat ou leader. Au départ, tout le monde est follower. Le leader entretient la relation avec les autres nœuds en envoyant des _heartbeat _régulièrement pour asseoir son autorité. De ce fait, lorsqu’un follower ne reçoit plus de message pendant un certain temps, il provoque une élection en vue d'élire un nouveau leader. 

Chaque follower en état de fonctionnement peut se porter candidat. Puis, chacun des nœuds va voter pour élire un nouveau leader. Le candidat qui obtient la majorité des votes est élu. 

C’est par le leader que toutes les modifications du système (requête d’écriture, configuration, paramétrage, ...) vont passer.


#### Le rondin de bois

Que se passe-t-il désormais lorsqu’une requête de mise à jour arrive au cluster ? Le leader reçoit la requête et ne commit pas le résultat dans son log (journalisation). Il doit d’abord propager l’information aux autres nœuds followers puis attendre qu’une majorité ait renvoyé leur acquittement. Dès que la majorité a ajouté la nouvelle entrée dans son log, elle est ensuite commit sur le leader, qui se charge de notifier les followers que cette dernière est commit. Le résultat de la requête est alors inscrit sur l’équivalent d’un “bulletin officiel”. En conséquence, après avoir ajouté la nouvelle entrée dans leurs logs, chaque follower applique désormais le ou les commandes du log, selon le consensus élaboré.

Cette procédure s’appelle la réplication de log. 

Pour se souvenir de Raft, il faudra se rappeler qu’un radeau (raft) est composé de rondins de bois (logs) liés les uns aux autres. C’est cette harmonisation des fichiers de journalisation, l’assurance d’une cohérence réciproque des logs, qui a donné son nom au framework. 


#### La promesse de valeur

Lorsque l’état d’une machine comprend un _committed_ _log entry, _le framework assure qu’aucune autre machine ne peut appliquer une commande différente pour le même index du log. Pour ce faire, le consensus se repose sur certaines propriétés : 



* sûreté de l'élection : un seul leader après chaque élection
* stratégie _append-only _: le leader ne peut ni supprimer ni surcharger une entrée de son log, il ne peut que rajouter après la dernière valeur commit
* _log matching _: si 2 entrées dans des logs différents possèdent le même terme et le même index, alors ces logs contiennent exactement les mêmes commandes. 
* _leader completeness _: c’est une propriété d’exhaustivité du log. Si une entrée a été commit par un leader, alors cette entrée sera nécessairement présente dans les logs des futurs leaders. 
* sûreté de la machine à état : si un serveur a **appliqué **une commande pour une entrée de son log, alors aucune autre machine ne peut appliquer une commande différente pour le même index de son log.


### Raft, par l’exemple


#### Exemple d’élection

Chaque serveur possède une machine à état et un log. Un contexte est lié à la machine à état. La stack trace permet en particulier de connaître les changements d'états. Chaque machine à état de chaque serveur exécute la même série de commande, et produit donc la même série de résultat pour obtenir la même série d’état. Le log enregistre les informations liées au cluster et à la vie dans le groupe (nœud défaillant, élection, réplication de log, …)

La figure 3 est une illustration de l’élection d’un nouveau leader. Le cluster comporte 5 serveurs : {S1, S2, S3, S4, S5}. S5  est tombé en panne assez rapidement et durant le terme 2. 

Le terme est défini par l’horloge logique du système. Cette horloge tient compte de la causalité, cela signifie que son métronome n’est pas animé par le temps.  Dès qu’un leader tombe en panne, il s’ensuit une élection et le début d’un nouveau terme pour le candidat élu. Le terme est une suite croissante d’entiers. A chaque leader correspond un terme. 

S3 était le leader avant qu’il ne tombe en panne. Puisque S1, S2, et S4 n’ont pas eu de réponse de S3, une élection a eu lieu. Chacun a voté pour soi la première fois (en vert) mais au second tour (en orange), S1 a été élu à l’unanimité. 



<p id="gdcalert8" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image8.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert9">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image8.png "image_tooltip")


<p id="gdcalert9" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image9.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert10">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image9.png "image_tooltip")


Figure 3 : Election d’un leader, tiré de la page [https://raft.github.io/](https://raft.github.io/) 

Certains candidats sont avantagés, à l’instar d’un lobby en opération, favorisant un candidat selon les règles suivantes et dans ce même ordre : 



1. favoriser le plus haut terme, puis en cas d’égalité 
2. favoriser le dernier nœud à avoir commit, puis 
3. favoriser le dernier nœud à avoir ajouter une nouvelle entrée à son log

Afin d’éliminer le déterminisme de l’algorithme, c'est-à-dire de devoir décrire tous les états d’une élection, Raft implique une logique basée sur l’introduction de temporisateur aléatoire. Ainsi, en cas d’égalité, pas d'insurrection ni de chaos, pas de mise à sac des institutions démocratiques du framework, il y aura juste une élection biaisée volontairement car son auteur - D. Ongaro - considère que cela n’a pas d’importance.


#### Exemple de réplication de log

Pour illustrer la réplication de log, les différents scénarios de la figure 4 sont explicités. 

En haut de la figure se situe l’index du log. Cet index permet de retrouver quelle commande a été exécutée ou non au sein des différents nœuds du cluster. Les commandes n’apparaissent pas sur cette figure dans un souci de clarté. Chaque boîte représente une entrée dans le log. Chaque valeur contenue dans une boîte représente le terme. Sept scénarios sont affichés : celui du leader (au terme 8) et les six suivants de (a) à (f).

Dans cette représentation:



* un follower peut ne pas avoir toutes les entrées : (a) et (b)
* un follower peut se retrouver avec des entrées supplémentaires : (c) et (d)
* ou les 2 : (e) et (f)

Dans l’exemple du scénario (f), l’un des 6 autres serveurs était leader durant le terme 1, puis le serveur (f) est passé leader. Le terme s’incrémente et vaut 2. Durant cette période, (f) reçoit 3 entrées dans son log puis tombe en panne. On constate qu’aucun autre serveur n’a reçu de message du leader durant le terme 2. Ces entrées n’ont donc pas été commit. Quelque temps après, (f) redémarre et est élu leader car c’est le dernier nœud à avoir ajouter une nouvelle entrée à son log. Il rajoute 5 entrées dans son log mais n’a pas le temps de propager le log auprès des autres serveurs car il tombe à nouveau en panne. Il va être en panne durant plusieurs termes. 

Le scénario (c) contient une entrée supplémentaire durant le terme 6 par rapport au leader du terme représenter en amont. Cela signifie que ce serveur a été élu leader au début du terme 6 puis a crash sans avoir eu le temps de commit sa dernière entrée à l’index 11. 

Pour information, une nouvelle entrée non commit peut être supprimée sans risque de perte de données : c’est une <span style="text-decoration:underline;">transaction avortée</span>. Excepté les scénarios (a) et (b), tous les autres scénarios contiennent des transactions avortées.  



<p id="gdcalert10" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image10.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert11">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image10.png "image_tooltip")


Figure 4 : représentation des logs de 7 machines pour chaque terme

Le terme, cette suite croissante d’entiers, est utilisé afin de détecter les incohérences entre les logs de chaque machine. Il permet aussi d’assurer les 5 propriétés clés de l’algorithme (exprimées tantôt dans le paragraphe sur la promesse de valeur).


## Les composants du cluster

Au départ, dans l’architecture du causal cluster, chaque serveur contenait exactement les mêmes données. Chaque base de données devait être une réplication exacte de l’ensemble des données. Ce n’est qu’à partir de Neo4j 4.0 que le partitionnement est apparu avec _Fabric._ 

Dans l’organisation du causal cluster, il y a deux types de serveur : le core server et le read replica. Un petit nombre de serveurs assure la gestion du cluster et sera le cerveau du groupe alors qu’un plus grand nombre de serveurs aura pour rôle de servir d’équivalent de cache, de reverse-proxy, .. la partie musculaire, celle qui va traiter tout le volume de la charge de travail. 


### Core server 

Lorsqu’une application envoie une requête d’écriture ou de mise à jour à Neo4j, c’est le _core server _qui la réceptionne. Il garantit en outre la sûreté des données. C’est lui le responsable de la circulation des informations dont la cohérence est assurée par le consensus Raft.  

Dès que le core server rejoint le cluster, il est immédiatement affecté à un groupe Raft. Comme vu précédemment, chaque groupe Raft possède un leader. Il est **indépendant**, ce qui signifie qu’un core server peut être leader pour une base de données et follower pour une autre.


### Read replica

Comme son nom l’indique, le read replica est en lecture seule. Ainsi sa seule mission est de traiter le débit massif des requêtes de lecture. Il n’est pas impliqué dans le consensus Raft. 

Dès qu’un read replica rejoint le cluster, il est inscrit sur un _whiteboard_ partagé entre tous les read replica pour la double raison de :



* pouvoir distribuer les requêtes entrantes 
* surveiller l’état du cluster 

Ne faisant pas partie du consensus Raft, la propriété évidente du tableau blanc collaboratif est que cela permet de scaler très facilement les read replica. En effet, ajouter un serveur consiste à l’inscrire sur le whiteboard sans avoir à gérer toutes les procédures du consensus.  

La figure 5 met en exergue les responsabilités des _core server_ (en bleu) et des _read replica_ (en vert). Une requête d’écriture appliquée par les core est ensuite propagée (à ne pas confondre avec la propagation du log) vers les read replica. En cas de lecture, le whiteboard est consulté et un read replica autorisé répond à la requête.



<p id="gdcalert11" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image11.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert12">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image11.png "image_tooltip")


<p id="gdcalert12" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image12.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert13">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image12.png "image_tooltip")


Figure 5 : répartition de la requête entrante dans le cluster


## Le pattern que l’on appelle bookmarking


### Causons causalité

Quand un changement intervenu sur l’un des nœuds du système est également le précurseur d’un changement auprès de ses voisins, l’ordre des événements est la conception que l’on se fait de l’ordre de causalité. Raft n’impose pas de frontière causale (_causal boundary_). Cela signifie que dans son processus de causalité, l’ordre des événements dans les logs n’est pas toujours le reflet de la réalité. Cela dépend de l’instant auquel la propagation du log a été effectuée.

Il n’existe pas de mécanisme pour stopper le service d’un client connecté à un serveur qui est en retard sur le leader. C’est ainsi qu’est conçu Raft et c’est normal dans les systèmes distribués.  


### Où est le marque-page ? 

Chez Neo4j, on pallie à ce manque de cohérence en introduisant la notion de _bookmark_. Le bookmark n’est en réalité qu’un simple token que l’on introduit dans la session. C’est une chaîne de caractère qui représente la dernière transaction que le client a vu. Donc, à chaque fois que le client souhaite interagir avec la base de données, le système intègre ce token et demande à la base de données de traiter la requête si et seulement si la version de la base est la même que celle du client. C’est un mécanisme de contrôle de concurrence optimiste. Plusieurs transactions peuvent être effectuées continuellement sans pour autant interférer l’une avec l’autre. Elles sont insensibles aux défaillances du réseau ou aux pannes de serveurs et aux conflits provoqués par des transactions concurrentes.


### Le cas classique

Supposons que l’on souhaite achever le processus d’identification d’une application. La première étape consisterait à créer son compte. La requête d’écriture (11), qui enregistre en base les identifiants de l’utilisateur, est prise en charge par un core server. Comme le montre la figure 6, la propagation du log n’a été effectuée que sur le serveur 3 depuis le serveur 1 d'où provient la requête. Lorsque l’utilisateur souhaite s’identifier, l’application interroge le serveur 5 qui n’est pas à jour. L’index de son log est à 9, il ne contient pas la dernière version commit par le leader. Il y aura donc un laps de temps durant lequel l’application indiquera que le couple d’identifiant n’est pas bon.

L’idée est d’introduire un bookmark afin de ne pas perdre la page. L’application demande à obtenir un bookmark qu’elle va ensuite intégrer dans sa requête. Elle peut très bien intégrer ce bookmark dans une URL, dans des metadata ou dans un cookie, pour générer la session. Cette session permettra à ce bookmark de faire l’aller-retour et donc de revenir avec les bonnes informations. 



<p id="gdcalert13" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image13.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert14">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image13.png "image_tooltip")


Figure 6 : requête de création de l’utilisateur

Côté serveur, le bookmark de la figure 7 indique que l’application est en attente d’une lecture à partir de l’id de transaction 11. Dans cet univers asynchrone, le serveur interrogé n’est pas encore à jour, il n’en est qu’à l’id 10. Neo4j va donc mettre en pause l’exécution de la tâche pendant un temps nécessaire à la propagation de la transaction 11. Il y a donc des garanties fortes que l’application puisse toujours lire a minima ce qu’elle a écrit en utilisant cet idiome. 



<p id="gdcalert14" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image14.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert15">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image14.png "image_tooltip")


Figure 7 : serveur 5 en attente de synchronisation de son log pour recevoir la commande 11




# Quelques plus de Neo4j

Neo4j comporte plusieurs attraits pour faciliter sa compréhension et son introduction. Certains d’entre eux sont présentés dans ce chapitre.   


## Drivers

Un court paragraphe est dédié à la présentation des drivers, c'est-à-dire des interfaces possibles avec Neo4j. 

Neo4j est propriétaire du protocole binaire Bolt. C’est grâce à Bolt que les communications entre l’application cliente et le serveur de base de données sont effectuées. Au sein du cluster Neo4j, Bolt permet de bénéficier d’un routage plus pertinent, avec répartition de la charge et gestion du _failover_. 

Neo4j bénéficie de plusieurs drivers officiels développés pour les langages / frameworks les plus répandues dans le monde du développement logiciel : 



* Python
* .NET
* Javascript
* Go 
* Java

Le schéma suivant met en avant l’architecture serveur dans l’exemple du driver python :



<p id="gdcalert15" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline drawings not supported directly from Docs. You may want to copy the inline drawing to a standalone drawing and export by reference. See <a href="https://github.com/evbacher/gd2md-html/wiki/Google-Drawings-by-reference">Google Drawings by reference</a> for details. The img URL below is a placeholder. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert16">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![drawing](https://docs.google.com/drawings/d/12345/export/png)

La communauté a également développé des drivers pour d’autres langages : PERL, R, ...


## Propriétés des graphs

La puissance des bases orientées graphe dispose de plusieurs atouts. L’un d’entre eux est la capacité d’appliquer sans peine les algorithmes de la théorie des graphs. Dans ce paragraphe, nous nous limiterons à la présentation d’un algorithme. La liste est conséquente et tous ne sont pas représentés dans la liste sur votre droite.

J’ai ajouté les sources du plugin dans le bon répertoire et créé un nouveau container avec les bonnes options pour pouvoir le faire tourner en local comme suit :



<p id="gdcalert16" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image15.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert17">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image15.png "image_tooltip")




<p id="gdcalert17" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image16.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert18">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image16.png "image_tooltip")


La prochaine étape consiste à créer un graph grâce à la requête suivante :



<p id="gdcalert18" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image17.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert19">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image17.png "image_tooltip")


Lorsque l’on travaille sur des jeux de données volumineux, Neo4j recommande d’effectuer une estimation pour avoir plus de détails. Notamment, il est nécessaire de connaître la place que prendra le graph en mémoire pour ne pas se retrouver avec des procédures qui échouent. 

Pour illustrer un algorithme de la librairie des graphs contenue dans Neo4j, j’ai choisi le _Triangle Count_. Il est facile à appréhender puisque comme son nom l’indique, il compte le nombre de triangle pour chaque nœud du graph. Un triangle est un ensemble de trois nœuds ou chacun des nœuds possède une relation avec les deux autres.  La procédure est la suivante :



<p id="gdcalert19" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image18.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert20">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image18.png "image_tooltip")


Le résultat présenté en figure 8 est intéressant. Nous pouvons constater d’abord qu’il n’est pas tout à fait le même que celui que nous avons fait précédemment avec Cypher, et pour cause, nous ne nous intéressons pas aux mêmes choses. Cette procédure aurait d’ailleurs pu être écrite à l’aide de Cypher mais cela aurait nécessité de connaître un peu mieux le langage avec, on l’imagine, des sous-requêtes imbriquées. 



<p id="gdcalert20" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image19.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert21">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image19.png "image_tooltip")


Figure 8 : nombre de triangles comptabilisés pour chaque personnage

Nous remarquons que c’est toujours Tyrion le plus social des personnages. Pour être plus précis, Tyrion est celui pour qui le plus de triangles a été comptabilisé. La maison Baratheon est mieux représentée, on y voit même Robert ! Joffrey est devant Stannis. Doit-on en conclure que Stannis, en voyageant, a rencontré plus d’individus que Joffrey ? Ou que Joffrey est ancré dans un tissu social plus compact que Stannis du fait de sa résidence à King’s Landing ? NSP.

La première procédure utilisée était en mode _stream_. Cela signifie qu’elle renvoie les résultats de l’algorithme appliqué au graph de la même manière qu’une requête Cypher. D’autres modes existent comme le stats ou certains réservés à l’écriture du résultat dans la base. Voici un exemple de mode _stats_ : 



<p id="gdcalert21" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image20.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert22">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image20.png "image_tooltip")


Le mode stats sert à renvoyer des informations sur l’application de l’algorithme. Plusieurs caractéristiques sont disponibles. Dans notre exemple, nous voyons que pour les 796 nœuds du graph, on recense 5655 triangles. 


## Neo4j, disponible sur une étagère


### Dépôts Github 

Neo4j dispose de moult dépôts en guise d’exemple servant à illustrer des applications différentes de l’usage de la base graph. Des exemples d’intégration de la solution au sein d’une stack populaire comme c’est le cas pour Python/Django, Neo4j propose aussi de montrer la valeur de son produit sur des jeux de données récupérés sur la toile. 

Le dépôt est sur Github et il est disponible à l’adresse suivante : [https://github.com/neo4j-examples](https://github.com/neo4j-examples). On y retrouve notamment un autre jeu de données de la saga Game of Thrones. 


### Sandbox en ligne 

Neo4j a développé une version en ligne de sa base de données. Sans sortir le moindre sou, il est possible de tester quelques fonctionnalités importantes pendant trois jours. Après s’être inscrit, des jeux de données sont disponibles comme celui des _panama papers_, des enquêtes criminelles, de la finale de la coupe du monde de foot féminin de 2019 ou sur la détection de fraude. Ironie du sort, j’ai sélectionné un jeu de données sur les trolls russes sur la plate-forme Twitter durant l’élection de D. Trump en 2015. 

Ce _data set_ explore les données fournies par NBC News suite à leur enquête sur ces trolls russe au sein de la plate-forme sociale.

Une mise en bouche savamment orchestrée par Neo4j nous présente différents aspects de la base graph. Cela va de la requête Cypher simple, vers d’autres requêtes moins triviales jusqu’à la mise en exergue de certains algorithmes. 

Fort de mon expérience sur Cypher, j’ai légèrement modifié une requête proposée pour en faire ressortir sur la figure 9 ce qui nous intéressait. 



<p id="gdcalert22" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image21.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert23">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image21.png "image_tooltip")


Figure 9 : sélection des tweets les plus partagés

La conclusion est que les principaux tweet répertoriés ne contiennent pas de troll totalement farfelus. A l’aide d’une autre requête, on parvient tout de même à se divertir : 



* #ThanksObama Terrorists have more rights than US citizens"
* #ThanksObama Our veterans are treated worse than immigrants"

Le tutoriel présente deux algorithmes dont la détection de communauté. On sent que de nombreuses histoires peuvent ressortir grâce aux graphs. L’outil nous aide à appréhender ce qu’il s’est passé, de quelle manière et quelle organisation était mise en place. 

Pour l’occasion, les russes étaient répartis en communauté autour de catégories définies. Ces catégories sont mises en exergue par la première procédure et les assignations des comptes twitter aux catégories définies par les requêtes Cypher.


## 

**Conclusion**

Il faut désormais conclure et c’est avec plaisir que j'ai pu combler mes lacunes dans la théorie des graphes, tout en approchant des concepts mis en lumière par des algorithmes. 

Personnellement séduit par Python et sa syntaxe simple et expressive, j’ai été ravi par ce qui a été proposé pour Cypher. Naïvement, après quelques tentatives fructueuses de requêtes simples, je trouve cette syntaxe terriblement efficace. C’est une syntaxe concise, dirigée sur les composants du domaine et leurs connexions. Cette approche visuelle est confortable et devient naturelle assez rapidement pour trouver de nouveaux patterns ou faire ressortir des données.

Il est important de rappeler que ce rapport n’aura pas parlé de tous les avantages d’une base orientée graphe. On pense notamment au fait que le stockage natif est conçu pour utiliser le système de fichiers d'une façon expressément compatible avec les graphes. Tout ceci est réalisé grâce à l’_index free adjacency_ que l’on pourrait schématiser par la traversée des voisins directs. Les nœuds et leurs relations sont stockés physiquement dans la même zone, ce qui améliore les chances de retrouver ses données en cache. Ainsi, parcourir une relation coûte peu cher en ressource, la latence de la requête est proportionnelle à la portion du graphe que l’on choisit d’inspecter.  

J’ai fait le choix de se contenter d’évoquer _Fabric_ sans rentrer dans les détails. Fabric est une fonctionnalité récente de Neo4j qui permet de faire du partitionnement des données. Il y a des implémentations techniques non évidentes avec notamment la librairie Graph Data Science, que nous avons utilisée. Cependant la raison pour laquelle Fabric n’a pas été présenté est parce que la fonctionnalité n’est disponible que dans sa version payante. 

Le causal cluster n’est également disponible que dans la version _Enterprise_ de Neo4j. Cependant, la réplication est un sujet plus ancien et on retrouve facilement de la documentation à ce sujet. Puisque le causal cluster repose sur le consensus Raft, il a donc paru essentiel d’en expliciter les contours. En réalité, plus j’en savais de Raft, plus je voulais en savoir.  Il est intéressant de voir comment leurs auteurs ont réussi à produire une assise qui sera répandue dans une grande partie des systèmes distribués. D’ailleurs le rôle premier du consensus Raft était de faire en sorte qu’il soit facilement appréhendable pour que la réussite de son implémentation soit maximale. Certains choix ont été dans ce sens, par exemple lorsque les auteurs choisissent de ne pas choisir plutôt que de décrire des procédures complexes pour arriver à un état. 

Cela peut paraître dommage que Fabric et le causal cluster soient payants mais au vu de tout ce que Neo4j produit pour l’adoption des bases orientées graphe, ce besoin de financement se comprend.

Une autre force de Neo4j est sa documentation. Elle est suffisamment détaillée pour comprendre dans les grandes lignes ce que l’on fait. En outre, sur les implémentations techniques ou la présentation des algorithmes, j’ai trouvé cela très complet. Les exemples de codes, interrogation de Neo4j sur la plateforme Github aident grandement. 

Est-ce que je ressens l’impact possible que pourrait avoir l’introduction d’une base orientée graphe dans mon métier de développeur back-end ? pas encore. Nous n’avons pas de nécessité d’interroger des données densément connectées. Alors je resterai attentif à la leçon enseignée par un professeur du CNAM : “si vous pouvez utiliser du relationnel, rester sur du relationnel”. 
