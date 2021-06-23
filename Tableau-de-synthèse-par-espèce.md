# Description de l'algorithme "Tableau de synthèse par espèce"

Cet algorithme vous permet, à partir des données d'observation enregistrées dans votre base de données métier,  d'obtenir un **tableau de synthèse par espèce** (couche PostGIS non spatiale) concernant une **zone d'étude présente dans votre projet QGis** (couche de type polygones).

**Pour chaque espèce** observée dans la zone d'étude considérée, le tableau fournit les informations suivantes :

- Identifiant VisioNature de l'espèce
- cd_nom et cd_ref
- Groupe taxonomique auquel elle appartient
- Nom français de l'espèce
- Nom scientifique de l'espèce
- Nombre de données
- Nombre de données / Nombre de données TOTAL 
- Nombre d'observateurs
- Nombre de dates
- Nombre de données de mortalité
- LR France 
- LR Rhône-Alpes 
- LR Auvergne 
- Directive Habitats 
- Directive Oiseaux 
- Protection nationale 
- Statut nicheur (pour les oiseaux)
- Nombre d'individus maximum recensé pour une observation
- Année de la première observation
- Année de la dernière observation
- Liste des communes 
- Liste des sources VisioNature

## Paramètres en entrée

[[images/tableau_synthese_espece.png]]

1. Le nom de la **connexion à votre base de données métier LPO** : vous pouvez la sélectionner à l'aide d'une liste déroulante qui recense l'ensemble de vos connexions PostgreSQL.

> :heavy_exclamation_mark: Ce plugin étant adapté à la **base de données LPO**, il est **impossible** de l'utiliser avec une autre connexion (vous obtiendrez un message d'erreur lors de l'exécution du traitement si vous ne sélectionnez pas cette connexion) !

***

2. La couche correspondant à votre **zone d'étude** : vous pouvez la sélectionner à l'aide d'une liste déroulante qui recense l'ensemble des couches de type polygones de votre projet QGis.

> :bulb: Si vous souhaitez réaliser votre traitement seulement sur certaines entités de votre couche zone d'étude, vous pouvez opérer une **sélection de ces entités** avant d'effectuer le traitement. Une fois l'algorithme lancé, cochez la case <kbd>Entité(s) sélectionnée(s) uniquement</kbd> dans la fenêtre des paramètres.

***

- Les **filtres** de requêtage :
3. <u>Filtre taxonomique</u> : vous pouvez **restreindre** l'analyse à certains **taxons** uniquement. Pour cela, sélectionnez le(s) groupe(s) taxonomique(s) qui vous intéresse(nt) dans la liste déroulante à choix multiples qui se trouve à votre disposition.

> :bulb: D'autres filtres taxonomiques (règnes, phylum, classes, ordres, familles, groupes 1 INPN, groupes 2 INPN) sont disponibles dans les `Paramètres avancés` (tout en bas).

> :bulb: Les "groupes taxonomiques" correspondent aux groupes présents sur VisioNature, tandis que les "groupes 1 INPN" et "groupes 2 INPN" sont rattachés au référentiel taxref.

4. <u>Filtre temporel</u> : vous pouvez **restreindre** l'analyse à une certaine **période**. Vous pouvez sélectionner les `5 dernières années`, les `10 dernières années`, ou bien personnaliser entièrement votre filtre en sélectionnant `Date de début - Date de fin` et en définissant ainsi vous-même une période précise à l'aide de calendriers.

***

5. Le **nom de votre couche en sortie** : la table attributaire de cette **couche PostGIS** (non spatiale) en sortie correspond au **tableau des résultats** attendu. La couche sera **ajoutée à la légende de votre projet** une fois l'algorithme exécuté. Sa table attributaire sera également ouverte par défaut afin que vous visualisiez les résultats. 
 
> :bulb: Enfin, vous pouvez choisir d'**enregistrer les résultats (contenu du tableau) dans la base de données** en cochant la case <kbd>Enregistrer les données en sortie dans une nouvelle table PostgreSQL</kbd>. La nouvelle table créée sera disponible dans votre <u>schéma par défaut</u> et aura pour nom celui que vous avez mentionné pour le paramètre précédent (sans majuscules ni espaces ni caractères spéciaux).

***

📢 Il vous est possible d'appliquer des **filtres personnalisés** en ajoutant des **clauses "where" en langage SQL** dans les `Paramètres avancés`. Pour retrouver les exemples possibles, rdv sur [cette page](https://github.com/lpoaura/PluginQGis-LPOData/wiki/Filtres-personnalis%C3%A9s-en-langage-SQL) !

## Exemple de résultats en sortie

[[images/res_tableau_synthese.png]]
