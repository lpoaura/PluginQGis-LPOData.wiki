# Configurations préalables
## Création de la connexion `PostGIS`
Dans QGIS, créez une nouvelle connexion PostGIS et nommez-la `geonature_lpo`, en choisissant les paramètres d'identification adaptés à votre situation.
## Enregistrement du fichier `startup.py`
Faites un clic droit sur [ce lien](files/startup.py), puis choisissez <kbd>Enregistrer la cible du lien sous...</kbd>. Enregistrez ensuite le fichier en question <kbd>startup.py</kbd> (**sans modifier son nom !**) à l'emplacement suivant de votre ordinateur : <kbd>C:\Users\VotreNomUtilisateur\AppData\Roaming\QGIS\QGIS3</kbd>

> :warning: Le dossier <kbd>VotreNomUtilisateur</kbd> correspond à **VOTRE propre** dossier utilisateur.

> :information_source: Le dossier <kbd>AppData</kbd> est un dossier **caché**, il est possible que vous ayez besoin de l'afficher manuellement !

# Installation du plugin
Pour installer le plugin QGis de la LPO AuRA, rdv tout d'abord sur la [page des releases du projet GitHub](https://github.com/lpoaura/PluginQgis-LPOData/releases). Cliquez sur la section <kbd>> Assets</kbd> de la dernière version disponible du plugin (<kbd>Latest release</kbd> en vert) et téléchargez le ZIP du code source.

[[images/github.png]]

> :warning: En raison du numéro de version, le nom du dossier racine présent dans le ZIP contient normalement le caractère **.** qui n'est pas valide lors de l'installation (ex : _PluginQgis-LPOData-**0.1.0**_). Ouvrez votre ZIP et renommez le dossier source avec le nom **PluginQgis-LPOData** par exemple, comme expliqué dans les images suivantes.

[[images/renommer_zip1.png]]
[[images/renommer_zip2.png]]

# Rdv sur QGis
Ouvrez à présent le **logiciel QGis (version 3.16)**. Dans l'onglet <kbd>Extension</kbd> > <kbd>Installer/Gérer les extensions...</kbd>, sélectionnez le menu <kbd>Installer depuis un ZIP</kbd>. A l'aide du bouton <kbd>...</kbd>, sélectionnez le ZIP que vous venez d'enregistrer sur votre ordinateur, puis cliquez sur <kbd>Installer le plugin</kbd>. Si un message d'avertissement apparaît, cliquez sur <kbd>Oui</kbd>.

[[images/extensions.png]]

En théorie, vous devriez voir apparaître un **nouvel icône** dans votre **Boîte à outils de traitements**, c'est celui de votre nouveau plugin : 

[[images/emplacement_plugin.png]]

Si ce n'est pas le cas, allez dans l'onglet <kbd>Extension</kbd> > <kbd>Installer/Gérer les extensions...</kbd> puis sur le menu <kbd>Installés</kbd> : assurez-vous que le plugin "Traitements de la LPO" est bien coché :white_check_mark: ! 

> :tada: Votre plugin LPO est prêt !






