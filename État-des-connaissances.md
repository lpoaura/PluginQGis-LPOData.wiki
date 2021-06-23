# Description de l'algorithme "État des connaissances"

Cet algorithme vous permet, à partir des données d'observation enregistrées dans votre base de données métier, d'obtenir un **état des connaissances par taxon** (couche PostGIS non spatiale), basé sur une **zone d'étude présente dans votre projet QGis** (couche de type polygones) et selon le **rang taxonomique de votre choix**, à savoir :
- Groupes taxonomiques 
- Règnes 
- Phylum 
- Classes 
- Ordres 
- Familles 
- Groupes 1 INPN 
- Groupes 2 INPN

Cet état des connaissances correspond en fait à un **tableau**, qui, **pour chaque taxon** observé dans la zone d'étude considérée, fournit les informations suivantes :

- Nombre de données
- Nombre de données / Nombre de données TOTAL 
- Nombre d'espèces
- Nombre d'observateurs
- Nombre de dates
- Nombre de données de mortalité 
- Nombre d'individus maximum recensé pour une observation 
- Année de la première observation 
- Année de la dernière observation 
- Liste des espèces impliquées 
- Liste des communes 
- Liste des sources VisioNature

## Paramètres en entrée

[[images/etat_des_connaissances.png]]

1. Le nom de la **connexion à votre base de données métier LPO** : vous pouvez la sélectionner à l'aide d'une liste déroulante qui recense l'ensemble de vos connexions PostgreSQL.

> :heavy_exclamation_mark: Ce plugin étant adapté à la **base de données LPO**, il est **impossible** de l'utiliser avec une autre connexion (vous obtiendrez un message d'erreur lors de l'exécution du traitement si vous ne sélectionnez pas cette connexion) !

***

2. La couche correspondant à votre **zone d'étude** : vous pouvez la sélectionner à l'aide d'une liste déroulante qui recense l'ensemble des couches de type polygones de votre projet QGis.

> :bulb: Si vous souhaitez réaliser votre traitement seulement sur certaines entités de votre couche zone d'étude, vous pouvez opérer une **sélection de ces entités** avant d'effectuer le traitement. Une fois l'algorithme lancé, cochez la case <kbd>Entité(s) sélectionnée(s) uniquement</kbd> dans la fenêtre des paramètres.

***

3. Le **rang taxonomique** qui vous intéresse (état des connaissances par groupe taxonomique, par règne, par phylum, par classe, par ordre, par famille, par groupe 1 INPN ou par groupe 2 INPN) : vous pouvez cocher le rang de votre choix.

***

- Les **filtres** de requêtage :
4. <u>Filtre taxonomique</u> : vous pouvez **restreindre** l'analyse à certains **taxons** uniquement. Pour cela, sélectionnez le(s) groupe(s) taxonomique(s) qui vous intéresse(nt) dans la liste déroulante à choix multiples qui se trouve à votre disposition.

> :bulb: D'autres filtres taxonomiques (règnes, phylum, classes, ordres, familles, groupes 1 INPN, groupes 2 INPN) sont disponibles dans les `Paramètres avancés` (plus bas, juste avant l'enregistrement des résultats).

> :bulb: Les "groupes taxonomiques" correspondent aux groupes présents sur VisioNature, tandis que les "groupes 1 INPN" et "groupes 2 INPN" sont rattachés au référentiel taxref.

5. <u>Filtre temporel</u> : vous pouvez **restreindre** l'analyse à une certaine **période**. Vous pouvez sélectionner les `5 dernières années`, les `10 dernières années`, ou bien personnaliser entièrement votre filtre en sélectionnant `Date de début - Date de fin` et en définissant ainsi vous-même une période précise à l'aide de calendriers.

***

6. Le **nom de votre couche en sortie** : la table attributaire de cette **couche PostGIS** (non spatiale) en sortie correspond au **tableau des résultats** attendu. La couche sera **ajoutée à la légende de votre projet** une fois l'algorithme exécuté. Sa table attributaire sera également ouverte par défaut afin que vous visualisiez les résultats. 

> :bulb: Vous pouvez choisir d'**enregistrer les résultats (contenu du tableau) dans la base de données** en cochant la case <kbd>Enregistrer les données en sortie dans une nouvelle table PostgreSQL</kbd>. La nouvelle table créée sera disponible dans votre <u>schéma par défaut</u> et aura pour nom celui que vous avez mentionné pour le paramètre précédent (sans majuscules ni espaces ni caractères spéciaux).

***

7. Le **type d'histogramme** qui vous intéresse pour la représentation des résultats : vous pouvez cocher le type de données de votre choix pour l'histogramme.

> Cette étape est **FACULTATIVE**, vous pouvez aussi l'ignorer.

***

📢 Il vous est possible d'appliquer des **filtres personnalisés** en ajoutant des **clauses "where" en langage SQL** dans les `Paramètres avancés`. Pour retrouver les exemples possibles, rdv sur [cette page](https://github.com/lpoaura/PluginQGis-LPOData/wiki/Filtres-personnalis%C3%A9s-en-langage-SQL) !

***

8. Enfin, vous pouvez choisir un **emplacement** pour enregistrer l'histogramme sur votre ordinateur (format image). 

> :warning: Cette dernière étape est **FACULTATIVE** : elle ne doit être complétée <u>**que si**</u> vous avez sélectionné un type d'histogramme !

## Exemple de résultats en sortie

[[images/res_etat_des_connaissances.png]]