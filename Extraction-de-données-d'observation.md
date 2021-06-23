# Description de l'algorithme "Extraction de données d'observation"

Cet algorithme vous permet d'**extraire des données d'observation** contenues dans votre base de données métier (couche PostGIS de type points) à partir d'une **zone d'étude présente dans votre projet QGis** (couche de type polygones). 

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

📢 Il vous est possible d'appliquer des **filtres personnalisés** en ajoutant des **clauses "where" en langage SQL** dans les `Paramètres avancés`. Voici quelques exemples : 
- Filtrer sur l'id VisioNature : `and source_id_sp = 386` ou `and source_id_sp in (386, 394, 370)`
- Filtrer sur le cd_nom : `and taxref_cdnom = 4001` ou `and taxref_cdnom in (4001, 4035, 3764)`
- Filtrer sur le nom vernaculaire : `and nom_vern = 'Rougegorge familier'` ou `and nom_vern in ('Rougegorge familier', 'Rougequeue noir', 'Mésange charbonnière')`
- Filtrer sur le nom scientifique : `and nom_sci = 'Erithacus rubecula'` ou `and nom_vern in ('Erithacus rubecula', 'Phoenicurus ochruros', 'Parus major')`
- Filtrer sur l'observateur : `and observateur = 'NOM Prénom'` ou `and observateur in ('NOM Prénom', 'NOM Prénom', 'NOM Prénom')`
- Filtrer sur le code de nidification : `and oiso_code_nidif = 1` ou `and oiso_code_nidif in (1, 2, 3)`
- Filtrer sur le statut nicheur : `and oiso_statut_nidif = 'Nicheur certain'` ou `and oiso_statut_nidif in ('Nicheur certain', 'Nicheur probable', 'Nicheur possible')`
- Filtrer sur l'altitude : `and altitude >= 1000 and altitude < 2000` ou `and (altitude <= 1000 or altitude > 2000)`
- Filtrer sur la mortalité : `and mortalite = true` ou `and mortalite = false`
- Filtrer sur la cause de mortalité : `and mortalite_cause = 'ROAD_VEHICLE'` ou `and mortalite_cause in ('ROAD_VEHICLE', 'HUNTING')`
- Filtrer sur le code étude : `and code_etude = 'EPOC'` ou `and code_etude in ('EPOC', 'EPOC-ODF')`
- Rechercher un mot ou une expression dans les commentaires : `and commentaires like '%mangeoire%'`
- Filtrer sur le comportement : 
  - Rechercher un comportement particulier : `and comportement @> '{"Se nourrit"}'`
  - Rechercher plusieurs comportements **simultanés** : `and comportement @> '{"Se nourrit", "Se déplace"}'`
  - Rechercher plusieurs comportements pas forcément simultanés : `and (comportement @> '{"Se nourrit"}' or comportement @> '{"Se déplace"}')`


***

6. Enfin, vous pouvez choisir d'**exporter cette couche de données d'observation** sous différents formats (à l'aide des <kbd>...</kbd> ) : *ShapeFile*, *GeoPackage*, nouvelle table PostGIS, etc. Vous aurez dans ce cas <u>**deux couches ajoutées à la légende**</u> : la couche PostGIS et la couche exportée.

> Cette dernière étape est **FACULTATIVE**, vous pouvez aussi `Ignorer la sortie` en ne touchant à rien.

> :warning: La **couche exportée** est une couche **figée** qui n'est pas rafraîchie à chaque réouverture de QGis, contrairement à la couche PostGIS.

:information_source: Dans un **souci d'ergonomie**, je vous conseille de modifier un **réglage** de votre Boîte à outils de traitements afin que le nom de votre couche exportée s'affiche correctement dans la légende, c'est-à-dire avec le nom que vous avez mentionné dans le chemin d'export ! Cliquez sur l'icône <kbd>Options</kbd> de votre Boîte à outils, déroulez le menu *Général* et cochez la case <kbd>Utiliser le nom de fichier comme nom de couche</kbd> ou <kbd>Préférer le nom de fichier en sortie comme nom de couche</kbd> selon les versions, ou encore <kbd>Prefer output filename for layer names</kbd> en anglais. Les captures suivantes vous aideront à réaliser cette manipulation.

[[images/options_boite_outils1.png]]
[[images/options_boite_outils2.png]]

## Exemple de résultats en sortie

[[images/res_extraction.png]]