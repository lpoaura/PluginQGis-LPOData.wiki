# Description de l'algorithme "Tableau de synthèse par intervalle de temps"

Cet algorithme vous permet, à partir des données d'observation enregistrées dans votre base de données métier, d'obtenir un **tableau bilan** (couche PostGIS non spatiale)... 
- par **année** <u>ou</u> par **mois** (au choix) 
- et par **espèce** <u>ou</u> par **groupe taxonomique** (au choix)

... basé sur une **zone d'étude présente dans votre projet QGis** (couche de type polygones) et selon une **période de votre choix**.

## Paramètres en entrée

[[images/tableau_intervalle.png]]

1. Le nom de la **connexion à votre base de données métier LPO** : vous pouvez la sélectionner à l'aide d'une liste déroulante qui recense l'ensemble de vos connexions PostgreSQL.

> :heavy_exclamation_mark: Ce plugin étant adapté à la **base de données LPO**, il est **impossible** de l'utiliser avec une autre connexion (vous obtiendrez un message d'erreur lors de l'exécution du traitement si vous ne sélectionnez pas cette connexion) !

***

2. La couche correspondant à votre **zone d'étude** : vous pouvez la sélectionner à l'aide d'une liste déroulante qui recense l'ensemble des couches de type polygones de votre projet QGis.

> :bulb: Si vous souhaitez réaliser votre traitement seulement sur certaines entités de votre couche zone d'étude, vous pouvez opérer une **sélection de ces entités** avant d'effectuer le traitement. Une fois l'algorithme lancé, cochez la case <kbd>Entité(s) sélectionnée(s) uniquement</kbd> dans la fenêtre des paramètres.

***

3. L'**agrégation temporelle** qui vous intéresse (bilan par année ou par mois) : vous pouvez cocher la division temporelle de votre choix. 

***

4. Vous pouvez choisir d'insérer dans votre tableau <u>**Par année**</u> des **colonnes dîtes "bilan" par intervalle de 5 ans** en cochant la case <kbd>Oui, je souhaite ajouter des colonnes dîtes "bilan" par intervalle de 5 ans</kbd>.

> :warning: Cette étape est **FACULTATIVE**, et elle ne peut être complétée <u>**que si**</u> vous avez sélectionné l'agrégation temporelle <u>**Par année**</u> !

> :warning: En cochant cette case, vous devez vous assurer de renseigner une période en années (cf. point suivant) qui soit <u>**divisible par 5**</u> ! *Exemple : 2011 - 2020.*

***

5. La **période** sur laquelle le tableau doit être construit : 
    * <u>Si vous avez sélectionné l'agrégation temporelle **Par année**</u> : vous pouvez renseigner une période à l'aide des zones de texte **Année de début** et **Année de fin**.
    > :warning: Dans ce cas, il est inutile que vous renseigniez un mois de début et un mois de fin !

    * <u>Si vous avez sélectionné l'agrégation temporelle **Par mois**</u> : vous pouvez renseigner une période à l'aide des listes déroulantes **Mois de début** et **Mois de fin**, ainsi que des zones de texte **Année de début** et **Année de fin**.

***

6. Le **rang taxonomique** qui vous intéresse (bilan par espèce ou par groupe taxonomique) : vous pouvez cocher le rang de votre choix.

***

7. Le **type d'agrégation** qui vous intéresse pour le **calcul des résultats** (affichage du nombre de données ou du nombre d'espèces) : vous pouvez cocher l'agrégation de votre choix.

> :warning: Si vous avez sélectionné <u>**Espèces**</u> pour le rang taxonomique, l'agrégation des résultats se fera automatiquement selon le <u>**Nombre de données**</u>.

***

8. <u>Filtre taxonomique</u> : vous pouvez **restreindre** l'analyse à certains **taxons** uniquement. Pour cela, sélectionnez le(s) groupe(s) taxonomique(s) qui vous intéresse(nt) dans la liste déroulante à choix multiples qui se trouve à votre disposition.

> :bulb: D'autres filtres taxonomiques (règnes, phylum, classes, ordres, familles, groupes 1 INPN, groupes 2 INPN) sont disponibles dans les `Paramètres avancés` (plus bas, juste avant l'enregistrement des résultats).

> :bulb: Les "groupes taxonomiques" correspondent aux groupes présents sur VisioNature, tandis que les "groupes 1 INPN" et "groupes 2 INPN" sont rattachés au référentiel taxref.

***

9. Le **nom de votre couche en sortie** : la table attributaire de cette **couche PostGIS** (non spatiale) en sortie correspond au **tableau des résultats** attendu. La couche sera **ajoutée à la légende de votre projet** une fois l'algorithme exécuté. Sa table attributaire sera également ouverte par défaut afin que vous visualisiez les résultats. 
 
> :bulb: Vous pouvez choisir d'**enregistrer les résultats (contenu du tableau) dans la base de données** en cochant la case <kbd>Enregistrer les données en sortie dans une nouvelle table PostgreSQL</kbd>. La nouvelle table créée sera disponible dans votre <u>schéma par défaut</u> et aura pour nom celui que vous avez mentionné pour le paramètre précédent (sans majuscules ni espaces ni caractères spéciaux).

***

10. Vous pouvez choisir de représenter les résultats sous la forme d'un **histogramme** du total (nombre de données ou nombre d'espèces selon ce que vous avez coché précédemment) par pas de temps choisi (par année ou par mois). Pour cela, cochez la case <kbd>Oui, je souhaite exporter les résultats sous la forme d'un histogramme...</kbd>.

> Cette étape est **FACULTATIVE**, vous pouvez aussi l'ignorer.

***

📢 Il vous est possible d'appliquer des **filtres personnalisés** en ajoutant des **clauses "where" en langage SQL** dans les `Paramètres avancés`. Pour retrouver les exemples possibles, rdv sur [cette page](https://github.com/lpoaura/PluginQGis-LPOData/wiki/Filtres-personnalis%C3%A9s-en-langage-SQL) !

***

11. Enfin, vous pouvez choisir un **emplacement** pour enregistrer l'histogramme sur votre ordinateur (format image). 

> :warning: Cette dernière étape est **FACULTATIVE** : elle ne doit être complétée <u>**que si**</u> vous avez choisi de représenter les résultats sous la forme d'un histogramme !

## Exemple de résultats en sortie
À venir...