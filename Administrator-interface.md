##### Table des matières
- [Utilisateurs](#Utilisateurs)
  * [Utilisateurs en attente](#Utilisateurs-en-attente)
  * [Utilisateurs autorisés](#Utilisateurs-autorisés)
  * [Les rôles](#Les-rôles)
- [Collections](#Collections)
- [Entrepôts](#Entrepôts)
  * [Ajouter une source](#Ajouter-une-source)
  * [Ajouter une couche](#Ajouter-une-couche)
- [Couches](#Couches)
- [Thèmes](#Thèmes)

---

# Interface administrateur

Un utilisateur authentifié et dont le rôle correspond à "administrateur" ou "éditeur" aura accès à l'interface d'administration (en haut à gauche de l'application).

![Accès à l'interface d'administration](pictures/administrator-interface-access.png)

Cette interface est composée de 5 onglets pour un administrateur et onglets pour un éditeur.

## Utilisateurs

**Cet onglet est accessible aux administrateurs uniquement.** Il liste les utilisateurs en attente d'accès à l'application et les utilisateurs autorisés à l'utliser.

### Utilisateurs en attente

Lorsqu'un utilisateur s'inscrit sur une plateforme NAMO GeoWeb, il est ajouté à la liste des **utilisateurs en attente** dans laquelle figurent son nom d'utilisateur et ses motivations (voir la section [Devenir contributeur et écrire des cartes narratives](./Become-a-contributor)). L'administrateur peut alors **autoriser** ou **refuser** l'accès à cet utilisateur.

* **Autoriser :** l'utilisateur est ajouté à la liste des **utilisateurs autorisés**. Il reçoit un mail pour l'informer de l'activation de son compte, peut désormais s'authentifier sur l'application et accéder à l'outil de contribution pour rédiger des cartes narratives.

* **Refuser :** la demande de l'utilisateur est rejetée et il en est informé par mail. Ses informations sont supprimées de la base de données. Il peut à tout moment refaire une demande d'inscription avec le même nom d'utilisateur et la même adresse mail.

### Utilisateurs autorisés

Tous les utilisateurs autorisés à s'authentifier pour contribuer à la plateforme sont listés dans cette section. Y figurent leur nom d'utilisateur, leur rôle et leurs motivations. Un administrateur peut **modifier le rôle** d'un utilisateur ou bien **le retirer de la liste**.

* **Modifier le rôle :** en cliquant sur le bouton des paramètres ![icone des paramètres](pictures/icon-parameters.png), l'utilisateur peut modifier le rôle d'un utilisateur (voir détails dans la section sur [les rôles](#Les-rôles)).

* **Retirer :** l'utilisateur est retiré de la liste des utilisateurs autorisés et ajouté à la liste des utilisateurs en attente. Il reçoit un mail lui indiquant de son compte a été suspendu pour une durée indéterminée. Ses cartes narratives ne seront pas supprimées et il peut à tout moment être ajouté à nouveau aux utilisateurs autorisés. Ce mécanisme peut servir à désactiver temporairement l'accès à un utilisateur (_ban_ temporaire).

### Les rôles

L'intérêt principal de la gestion des utilisateurs et de leur attribuer un rôle. Il existe pour le moment **trois rôles dans une plateforme NAMO GeoWeb** :

* **Administrateur (`admin`) :** il a tous les droits sur l'application et peut :
  * Altérer le rôle d'un autre utilisateur
  * Autoriser ou refuser l'accès à la plateforme à tous les utilisateurs
  * Gérer les collections des cartes narratives (cf. [l'onglet Collections](#Collections))
  * Rédiger des cartes narratives (cf. [L'outil de contribution et rédiger une carte narrative](./Storytool-interface))
  * Éditer et gérer la publication des cartes narratives des autres utilisateurs (cf. [L'outil de contribution et rédiger une carte narrative](./Storytool-interface))
  * Gérer les entrepôts de données (cf. [Entrepôts](#Entrepôts))
  * Gérer les couches disponibles dans l'application (cf. [Couches](#Couches))
  * Gérer les thèmes dans lesquels classer les couches (cf. [Thèmes](#Thèmes))

* **Éditeur (`editor`) :** il a la possibilité de gérer le contenu de l'application et peut :
  * Gérer les collections des cartes narratives (cf. [l'onglet Collections](#Collections))
  * Rédiger des cartes narratives (cf. [L'outil de contribution et rédiger une carte narrative](./Storytool-interface))
  * Éditer et gérer la publication des cartes narratives des autres utilisateurs (cf. [L'outil de contribution et rédiger une carte narrative](./Storytool-interface))
  * Gérer les entrepôts de données (cf. [Entrepôts](#Entrepôts))
  * Gérer les couches disponibles dans l'application (cf. [Couches](#Couches))
  * Gérer les thèmes dans lesquels classer les couches (cf. [Thèmes](#Thèmes))

* **Contributeur (`contributor`) :** il a la possibilité de participer à l'enrichissement de la plateforme en rédigeant des cartes narratives. Celles-ci ne peuvent être publiées qu'après la validation d'un administrateur ou d'un éditeur (cf. [l'onglet Collections](#Collections))

Le rôle d'un utilisateur peut être modifié à tout moment par un administrateur. 

## Collections

Cet onglet permet de gérer les collections dans lequelles classer les cartes narratives (cf. [L'outil de contribution et rédiger une carte narrative](./Storytool-interface)).

* **Ajouter une nouvelle collection :** cliquez sur le bouton `+` en bas de la liste.

* **Renommer une collection existante :** cliquez sur le bouton des paramètres ![icone des paramètres](pictures/icon-parameters.png) pour accéder aux options et choisissez "Renommer", puis entrez le nouveau nom souhaité dans le champ qui s'affiche.

* **Réordonner les collections :** faites un simple glisser-déposer vers le haut ou vers le bas pour réordonner les collections (placer le curseur sur une collection, cliquer et maintenez le clic pour la déplacer avec votre souris, puis relâchez-là à sa nouvelle position).

> Note : La position "Aucune" ne peut pas être réordonnée. Sa position est fixée en bas de la liste.

* **Supprimer une collection :** cliquez sur le bouton des paramètres ![icone des paramètres](pictures/icon-parameters.png) et choisissez "Supprimer", puis confirmez votre choix. **Attention, cette action est définitive !** 

> Note : Lorsqu'une collection est supprimée, toutes les cartes narratives qu'elle contient sont ajoutées à la collection "Aucune".

## Entrepôts

Cet onglet permet d'ajouter de nouvelles sources / de nouveaux entrepôts de données à partir desquels récupérer les couches à afficher dans l'application. 

### Ajouter une source

Pour ajouter un entrepôt, cliquez sur "Ajouter une nouvelle source" pour ouvrir le panneau de configuration des sources.

![Panneau de gestion des sources](pictures/source-config-test.png)

1. **Capabilities :** collez-ici le lien pour accéder aux capabilities (requête `GetCapabilities`) du serveur.

2. **Nom de la source de données :** choisissez un nom pour votre source de données.

3. **Type de serveur :** correspond au type de serveur auquel vous souhaitez vous connecter. Cette valeur correspond à `ol/source/WMSServerType` d'OpenLayers (cf. [documentation de l'API](https://openlayers.org/en/latest/apidoc/module-ol_source_WMSServerType.html)).

> Note : Si vous avez un doute, vous pouvez conserver le type de serveur "other". Pour plus d'informations, référez-vous à la documentation d'OpenLayers.

4. **Table des couches :** répertorie les couches accessibles à partir de l'url des capabilities. Elle permet de vérifier que l'url a fonctionné et qu'il est possible d'ajouter des couches à l'application. Cette table n'apparaît qu'après un test de connexion positif et est remplacée par un message d'erreur en cas de problème.

5. **Tester la connexion :** permet de tester l'url `GetCapabilities` actuellement entrée dans le champ 1). Si le test est une réussite, une table des couches apparaît 4) et l'utilisateur peut confirmer l'ajout de la source de données à l'application 6). En cas d'échec, un message d'erreur est affiché à la place de la table.

6. **Confirmer :** rendu disponible après un test de connexion positif, il permet d'ajouter la source de données à la base de données.

7. **Cancel :** permet d'annuler les actions en cours en fermant la fenêtre (fonctionne aussi en cliquant sur la croix `X` du coin supérieur droit).

> Note : Les erreurs dans la récupération des données sont principalement causées par une erreur dans l'url `GetCapabilities` ou l'utilisation d'une autre version que la `1.3.0`. Testez l'url en la collant directement dans la barre de recherche de votre navigateur pour vérifier qu'elle pointe bien vers le serveur et que les couches sont accessibles.

> Note : Une autre erreur est affichée lorsque vous essayez de lire des couches "imbriquées". C'est par exemple le cas pour des capabilities de MapServer qui ne sont pas encore supportées par NAMO GeoWeb. **Cette fonctionnalité sera rapidement ajoutée lors de développements futurs.**

L'utilisateur a ensuite la possibilité d'interagir avec les sources de données enregistrées dans l'application.

### Ajouter une couche 

Cliquez sur le bouton "Ajouter une couche" associé à une source de données pour ouvrir le panneau "Ajouter une nouvelle couche".

![Panneau d'ajout de couche](pictures/source-layers-management-panel.png)

La table des couches disponibles à partir de cette source vous permet d'accéder à leur nom et leur titre.

1. Vous pouvez rechercher une couche par nom ou part titre dans la liste.

2. La couche `rivage:dcea_2013` n'est pas encore ajoutée à l'application comme l'indique le bouton "Ajouter".

3. La mention "Déjà disponible" dans la dernière colonne indique que la couche `rivage:InfluenceAgriculture` est déjà ajoutée à l'application.

> Note : Être "ajoutée à l'application" signifie d'une couche qu'elle est accessible dans le panneau "Couches" de l'application et qu'elle peut être utilisée dans la création de cartes narratives.

4. Le bouton "Cancel" permet d'annuler les actions en cours en fermant la fenêtre (fonctionne aussi en cliquant sur la croix `X` du coin supérieur droit).

Pour ajouter une nouvelle couche à l'application, cliquez sur "Ajouter". Le panneau de configuration des couches s'ouvre.

![Panneau de configuration de la couche](pictures/layer-config-panel.png)

1. **Nom :** Le nom de la couche. Il provient du serveur.

2. **Source :** La source de la couche. Le nom affiché est celui sous lequel le serveur a été enregistré dans NAMO GeoWeb (cf. [Ajouter une source](#Ajouter-une-source), point 2)).

3. **Titre :** Le titre de la couche. Il est défini par l'utilisateur et apparaît dans l'onglet "Couches" et dans l'outil de contribution aux cartes narratives. Il prend la valeur du **nom de la couche** par défaut.

> Note : Nous vous conseillons de choisir un nom parlant et facile à comprendre par les utilisateurs de la plateforme.

4. **Thème :** Le thème dans lequel classer la couche de données (cf. [Thèmes](#Thèmes)), visible dans l'onglet "Couches" et dans l'outil de contribution aux cartes narratives.

5. **Opacité :** Ce champ correspond à l'opacité par défaut de la couche lorsque l'application charge. Ce champ peut toujours être modifié par l'utilisateur par la suite (1 = couche visible, 0 = couche transparente). **Par défaut, l'opacité de la couche est égale à 1.

6. **zIndex :** Ce champ correspond au zIndex de la couche et permet de régler leur ordre d'affichage sur la carte. Une valeur élevée fera s'afficher la couche par-dessus les autres, une valeur faible la fera s'afficher en-dessous.
Nous vous conseillons de savoir ce que vous faites avant de modifer cette valeur, sinon laissez-la par défaut. Nous vous conseillons quelques valeurs ci-dessous pour vous guider :
    * 0 pour les couches de polygones à couverture importante (ex: emprise d'un pays)
    * 50 pour les couches de polygones à couverture plus faible ou plus éparses, les lignes, etc.
    * 100 pour les couches de points, les flèches, etc.
Pour plus d'informations : [zIndex dans la documentation OpenLayers](https://openlayers.org/en/latest/apidoc/module-ol_layer_Layer-Layer.html#setZIndex.)

7. **Enregistrer :** Permet d'enregistrer les modifications et d'ajouter la couche à la liste des couches de données disponibles dans l'application. Son statut passera à "Déjà disponible" dans la fenêtre "Ajouter une nouvelle couche" (cf. ci-dessus) et elle sera référencée dans l'onglet [Couches](#Couches).

8. **Cancel :** permet d'annuler les actions en cours en fermant la fenêtre (fonctionne aussi en cliquant sur la croix `X` du coin supérieur droit).

## Couches

Cet onglet référence la liste des couches qui sont accessibles dans l'application. Pour chaque couche sont renseignés les champs suivants :

* son identifiant (`id`)
* le nom du serveur source (`server_name`)
* le nom de la couche tel qu'il apparaît dans le serveur source (`name`)
* le titre de la couche (`title`)
* le thème auquel elle appartient (`theme`, cf. [Thèmes](#Thèmes))

L'utilisateur a la possibilité d'éditer une couche ou de la supprimer.

* **Éditer :** Ouvre le panneau de configuration de la couche (cf. illustration précédente) et permet de modifier son titre, son thème, son opacité et son zIndex.

* **Supprimer :** Permet de supprimer la couche. Une confirmation est nécessaire. **Attention, cette action est irréversible.**

## Thèmes

Cet onglet permet de gérer les thèmes dans lequelles classer les couches disponibles dans l'application. Il se présente de la même manière que l'onglet [Collections](#Collections).

* **Ajouter un nouveau thème :** cliquez sur le bouton `+` en bas de la liste.

* **Renommer un thème existant :** cliquez sur le bouton des paramètres ![icone des paramètres](pictures/icon-parameters.png) pour accéder aux options et choisissez "Renommer", puis entrez le nouveau nom souhaité dans le champ qui s'affiche.

* **Réordonner les thèmes :** faites un simple glisser-déposer vers le haut ou vers le bas pour réordonner les thèmes (placer le curseur sur une collection, cliquer et maintenez le clic pour la déplacer avec votre souris, puis relâchez-là à sa nouvelle position).

> Note : La position "Autres" ne peut pas être réordonnée. Sa position est fixée en bas de la liste.

* **Supprimer un thème :** cliquez sur le bouton des paramètres ![icone des paramètres](pictures/icon-parameters.png) et choisissez "Supprimer", puis confirmez votre choix. **Attention, cette action est définitive !** 

> Note : Lorsqu'un thème est supprimé, toutes les couches qu'il contient sont ajoutées au thème "Autres".