# Description de l'algorithme "Extraction de données d'observation"

Cet algorithme vous permet d'**extraire des données d'observation** contenues dans votre base de données métier (couche PostGIS de type points) à partir d'une **zone d'étude présente dans votre projet QGis** (couche de type polygones). 
Toutes les données sont inclues dans l'extraction qu'elles soient valides ou non.

## Paramètres en entrée

[[images/extraction.png]]


1. Le nom de la **connexion à votre base de données métier LPO** : vous pouvez la sélectionner à l'aide d'une liste déroulante qui recense l'ensemble de vos connexions PostgreSQL.

> :heavy_exclamation_mark: Ce plugin étant adapté à la **base de données LPO**, il est **impossible** de l'utiliser avec une autre connexion (vous obtiendrez un message d'erreur lors de l'exécution du traitement si vous ne sélectionnez pas cette connexion) !

***

2. La couche correspondant à votre **zone d'étude** : vous pouvez la sélectionner à l'aide d'une liste déroulante qui recense l'ensemble des couches de type polygones de votre projet QGis.

> :bulb: Si vous souhaitez réaliser votre traitement seulement sur certaines entités de votre couche zone d'étude, vous pouvez opérer une **sélection de ces entités** avant d'effectuer le traitement. Une fois l'algorithme lancé, cochez la case <kbd>Entité(s) sélectionnée(s) uniquement</kbd> dans la fenêtre des paramètres.

***

- Les **filtres** de requêtage :
3. <u>Filtre taxonomique</u> : vous pouvez **restreindre** l'analyse à certains **taxons** uniquement. Pour cela, sélectionnez le(s) groupe(s) taxonomique(s) qui vous intéresse(nt) dans la liste déroulante à choix multiples qui se trouve à votre disposition.

> :bulb: D'autres filtres taxonomiques (règnes, phylum, classes, ordres, familles, groupes 1 INPN, groupes 2 INPN) sont disponibles dans les `Paramètres avancés` (plus bas, juste avant l'enregistrement des résultats).

> :bulb: Les "groupes taxonomiques" correspondent aux groupes présents sur VisioNature, tandis que les "groupes 1 INPN" et "groupes 2 INPN" sont rattachés au référentiel taxref.

4. <u>Filtre temporel</u> : vous pouvez **restreindre** l'analyse à une certaine **période**. Vous pouvez sélectionner les `5 dernières années`, les `10 dernières années`, ou bien personnaliser entièrement votre filtre en sélectionnant `Date de début - Date de fin` et en définissant ainsi vous-même une période précise à l'aide de calendriers.

***

5. Le **nom de votre couche en sortie** : vous pouvez donner un nom à votre couche de données d'observation, qui sera **ajoutée à la légende de votre projet** une fois l'algorithme exécuté.

***

📢 Il vous est possible d'appliquer des **filtres personnalisés** en ajoutant des **clauses "where" en langage SQL** dans les `Paramètres avancés`. Pour retrouver les exemples possibles, rdv sur [cette page](https://github.com/lpoaura/PluginQGis-LPOData/wiki/Filtres-personnalis%C3%A9s-en-langage-SQL) !

***

6. Enfin, vous pouvez choisir d'**exporter cette couche de données d'observation** sous différents formats (à l'aide des <kbd>...</kbd> ) : *ShapeFile*, *GeoPackage*, nouvelle table PostGIS, etc. Vous aurez dans ce cas <u>**deux couches ajoutées à la légende**</u> : la couche PostGIS et la couche exportée.

> Cette dernière étape est **FACULTATIVE**, vous pouvez aussi `Ignorer la sortie` en ne touchant à rien.

> :warning: La **couche exportée** est une couche **figée** qui n'est pas rafraîchie à chaque réouverture de QGis, contrairement à la couche PostGIS.

:information_source: Dans un **souci d'ergonomie**, je vous conseille de modifier un **réglage** de votre Boîte à outils de traitements afin que le nom de votre couche exportée s'affiche correctement dans la légende, c'est-à-dire avec le nom que vous avez mentionné dans le chemin d'export ! Cliquez sur l'icône <kbd>Options</kbd> de votre Boîte à outils, déroulez le menu *Général* et cochez la case <kbd>Utiliser le nom de fichier comme nom de couche</kbd> ou <kbd>Préférer le nom de fichier en sortie comme nom de couche</kbd> selon les versions, ou encore <kbd>Prefer output filename for layer names</kbd> en anglais. Les captures suivantes vous aideront à réaliser cette manipulation.

[[images/options_boite_outils1.png]]
[[images/options_boite_outils2.png]]

Les codes atlas visibles dans les données brutes sont les codes "Biolovision" et non les codes utilisés classiquement sur Faune-France. Le libellé est correct mais le chiffre diffère des chiffres vus habituellement. Le tableau suivant les présente https://wiki.biolovision.net/Correspondance_codes_atlas.

Si vous souhaitez transformer les codes Biolovisionen en codes EBCC le plus simple est d'enregistrer les données puis d'aller dans la calculatrice de champs est de créer un nouveau champs à partir de cette formule : 
`if("oiso_code_nidif" =0,NULL,
if("oiso_code_nidif" =1,NULL,
if("oiso_code_nidif" =2,1,
if("oiso_code_nidif" =3,2,
if("oiso_code_nidif" =4,3,
if("oiso_code_nidif" =5,4,
if("oiso_code_nidif" =6,5,
if("oiso_code_nidif" =7,6,
if("oiso_code_nidif" =8,7,
if("oiso_code_nidif" =9,8,
if("oiso_code_nidif" =10,9,
if("oiso_code_nidif" =11,10,
if("oiso_code_nidif" =12,11,
if("oiso_code_nidif" =13,12,
if("oiso_code_nidif" =14,13,
if("oiso_code_nidif" =15,14,
if("oiso_code_nidif" =16,14,
if("oiso_code_nidif" = 17,11,
if("oiso_code_nidif" =18,15,
if("oiso_code_nidif" =19,16,
if("oiso_code_nidif" =100,99,
"oiso_code_nidif")))))))))))))))))))))`


## Exemple de résultats en sortie

[[images/res_extraction.png]]