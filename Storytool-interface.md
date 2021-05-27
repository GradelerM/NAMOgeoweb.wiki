##### Table des matières
- [Liste des cartes](#Liste-des-cartes)
  * [Le statut d'une carte narrative](#Le-statut-dune-carte-narrative)
  * [Créer une nouvelle carte narrative](#Créer-une-nouvelle-carte-narrative)
  * [Gérer mes cartes narratives](#Gérer-mes-cartes-narratives)
  * [Les cartes narratives en attente de publication](#Les-cartes-narratives-en-attente-de-publication)
  * [Les cartes narratives publiées](#Les-cartes-narratives-publiées)
- [Informations](#Informations)
- [Éditeur](#Éditeur)
  * [Déroulé de ma carte narrative](#Déroulé-de-ma-carte-narrative)
  * [Contenu du chapitre](#Contenu-du-chapitre)
    * [Bloc de texte](#Bloc-de-texte)
    * [Bloc d'image](#Bloc-dimage)
  * [Carte du chapitre](#Carte-du-chapitre)
- [Aperçu](#Aperçu)
- [Publier](#Publier)

---

# Outil de contribution

Un utilisateur authentifié aura accès à l'outil de contribution (en haut à gauche de l'application).

![Accès à l'outil de contribution](pictures/contribution-interface-access.png)

> Note : Certaines instances de NAMO GeoWeb ont ajouté une page explicative sur l'outil de contribution. Si c'est le cas, il vous suffit de cliquer sur "Créer ou éditer une carte narrative" pour accéder à l'outil.

## Liste des cartes

En arrivant sur l'outil, l'application recherche si l'utilisateur authentifié a déjà créé des cartes narratives et les lui affiche sous forme de liste en renseignant leur titre et leur statut.

![Liste des cartes narratives](pictures/list-storymaps-contributor.png)

1. **Ajouter une nouvelle carte narrative :** Permet à l'utilisateur de créer une nouvelle carte narrative à l'état de brouillon (cf. [Créer une nouvelle carte narrative](#Créer-une-nouvelle-carte-narrative)).

2. **Liste de mes cartes narratives :** Liste les cartes narratives dont l'utilisateur est le propriétaire et lui donne la possibilité de les éditer ou les supprimer (cf. [Gérer mes cartes narratives](#Gérer-mes-cartes-narratives))

3. **Liste des cartes narratives en attente de validation :** Liste les cartes narratives en attente de validation par un administrateur ou un éditeur de la plateforme pour être publiées, avec la possibilité de les éditer (cf. [Les cartes narratives en attente de publication](#Les-cartes-narratives-en-attente-de-publication)). **Accessible uniquement par un utilisateur administrateur ou éditeur.**

4. **Liste des cartes narratives publiées :** Liste les cartes narratives publiées sur l'application, avec la possibilité de les éditer. (cf. [Les cartes narratives publiées](#Les-cartes-narratives-publiées))**Accessible uniquement par un utilisateur administrateur ou éditeur.**

### Le statut d'une carte narrative

Une carte narrative peut avoir 3 status différents : "Brouillon" (`draft`), "En attente de validation" (`pending`) et "Publiée" (`published`).

* **Brouillon (`pending`) :** La carte narrative est en cours de rédaction et seul son auteur peut y accéder, la consulter, l'éditer et la supprimer.

* **En attente de publication (`pending`) :** La carte narrative a été complétée par son auteur qui indique aux administrateurs et éditeurs de la plateforme qu'il souhaite la publier. Une carte en attente de validation peut être consultée et éditée par les administrateurs et les éditeurs, **mais ils ne peuvent pas la supprimer**.

* **Publiée (`published`) :** La carte a été publiée par un administrateur ou un éditeur. Elle est accessible en consultation sur la plateforme.

### Créer une nouvelle carte narrative

Il suffit à l'utilisateur de cliquer sur le bouton "Ajouter une nouvelle carte narrative". Une nouvelle carte narrative est alors créée avec le statut de **brouillon** et l'auteur peut l'éditer.

### Gérer mes cartes narratives

Sous la mention "Liste de mes cartes narratives" se trouve la liste des cartes dont l'utilisateur actuel est l'auteur.

* **Titre :** Le titre défini par l'auteur de la carte narrative.

* **Statut :** Le [statut](#Le-statut-dune-carte-narrative) actuel de la carte narrative. **Les cartes publiées apparaîssent en rouge.**

* **Éditer :** Permet d'éditer la carte narrative en l'ouvrant dans l'éditeur.

> Note : Éditer une carte narrative publiée la fera instantanément passer du statut de "publiée" à "en attente de publication" et la retirera de la bibliothèque des cartes narratives (consultation par les utilisateurs de la plateforme). Cette carte narrative nécessitera à nouveau une validation par un administrateur ou un éditeur de la plateforme.

* **Supprimer :** Permet de supprimer la carte narrative après confirmation. **Attention, cette action est irréversible.**

> Note : Seul l'auteur d'une carte narrative peut la supprimer. Ni un administrateur ni un éditeur ne pourra supprimer la carte narrative d'un autre utilisateur.

### Les cartes narratives en attente de publication

**Administrateurs et éditeurs seulement.**

Il s'agit de la liste des cartes narratives qui sont actuellement en attente de validation sur la plateforme.

* **Titre :** Le titre défini par l'auteur de la carte narrative.

* **Auteur :** Le nom d'utilisateur de l'auteur de la carte narrative.

* **Éditer :** Permet d'éditer la carte narrative de l'utilisateur et éventuellement de [confirmer sa publication](#Publier).

> Note : Si l'utilisateur est propriétaire d'une carte narrative en attente de publication, elle ne sera pas visible ici mais dans [la liste de ses cartes narratives](#Gérer-mes-cartes-narratives).

### Les cartes narratives publiées

Il s'agit de la liste des cartes narratives qui sont actuellement publiées sur la plateforme.

* **Titre :** Le titre défini par l'auteur de la carte narrative.

* **Auteur :** Le nom d'utilisateur de l'auteur de la carte narrative.

* **Éditer :** Permet d'éditer la carte narrative de l'utilisateur. **Attention, éditer une carte narrative publiée la fera instantanément passer du statut de "publiée" à "en attente de publication" et la retirera de la bibliothèque des cartes narratives (consultation par les utilisateurs de la plateforme). Cette carte narrative nécessitera à nouveau une validation par un administrateur ou un éditeur de la plateforme.**

> Note : Si l'utilisateur est propriétaire d'une carte narrative publiée, elle ne sera pas visible ici mais dans [la liste de ses cartes narratives](#Gérer-mes-cartes-narratives).

## Informations

Une fois que l'utilisateur a choisi de créer ou d'éditer une carte narrative, il accède à l'outil d'édition de la carte à partir du premier onglet "Informations". Celui-ci permet de renseigner les informations générales sur la carte.

![Panneau "Informations"](pictures/storytool-informations.png)

1. **Titre de ma carte narrative :** Correspond au titre que l'utilisateur souhaite donner à la carte narrative.

> Note : Les titres de cartes narratives sont uniques. Si le titre renseigné correspond déjà à une autre carte, alors il sera automatiquement tronqué. Cette aspect sera amélioré avec l'ajout de messages d'erreur lors de développements futurs.

2. **Collection dans laquelle classer la carte narrative :** Collection dans laquelle classer la carte narrative, visible dans l'onglet "Cartes narratives" de l'application. Les différentes collections sont définies par les administrateurs et les éditeurs de l'application dans l'[interface d'administration](./Administrator-interface#Collections).

3. **Résumé de ma carte narrative :** Résumé succint tel qu'il apparaît dans l'onglet "Cartes narratives" de l'application, sous le titre de celle-ci. Le résumé doit permettre à un utilisateur de comprendre rapidement de quoi va parler la carte narrative.

4. **Mentions légales :** Champ supplémentaire pour mentionner d'éventuels co-auteurs ou d'autres mentions légales.

## Éditeur

L'onglet d'édition est au cœur de l'outil car il permet d'ajouter du contenu à la carte narrative. Il se divise en trois parties :

![Panneau "Éditeur"](pictures/storytool-editor.png)

1. **[Déroulé de ma carte narrative](#Déroulé-de-ma-carte-narrative)**

2. **[Contenu du chapitre](#Contenu-du-chapitre)**

3. **[Carte du chapitre](#Carte-du-chapitre)**

### Déroulé de ma carte narrative

Il correspond à la table des matières de la carte narrative et contient un avant-propos et des chapitres. L'avant-propos est présent sur chaque carte narrative et ne peut pas être supprimé.

* **Pour ajouter un chapitre**, cliquez sur le `+` en bas de la liste.

* **Pour sélectionner un chapitre et l'ouvrir dans l'éditeur de contenu et l'éditeur de carte**, cliquez dessus.

> Note : Sur l'exemple, c'est le Chapitre 1 qui est sélectionné et en cours d'édition.

* **Pour réordonner les chapitres**, faites un simple glisser-déposer vers le haut ou vers le bas (placer le curseur sur un chapitre, cliquer et maintenir le clic pour la déplacer avec votre souris, puis relâcher à sa nouvelle position).

* **Pour supprimer un chapitre**, cliquez sur le bouton paramètres ![Paramètres](pictures/icon-parameters.png) associé et sélectionnez "Supprimer". Le chapitre et son contenu seront supprimés après confirmation. **Attention, cette action est irréversible.**

### Contenu du chapitre

Une fois le chapitre activé (en cliquant dessus) il est possible d'éditer son contenu. **Dans NAMO GeoWeb, les chapitres des cartes narratives sont découpés en "blocs".** Il en existe pour le moment deux sortes : les blocs de texte et les blocs d'image. Il est aussi possible de **réordonner les blocs** qui composent un chapitre de la même manière qu'on réordonne les chapitres du "Déroulé de ma carte narrative".

> Note : D'autres blocs sont en cours de développement, comme le bloc "YouTube" permettant d'insérer une vidéo en provenance de YouTube dans une carte narrative.

#### Bloc de texte

Les blocs de texte correspondent aux éléments textuels des cartes narratives et sont rédigés au format markdown. Il est ainsi possible de les formater en ajoutant des titres, des paragraphes, des listes, etc.

**Pour basculer en mode édition et commencer à taper du texte, il suffit de cliquer sur le contenu du bloc.**

_Contenu du bloc :_

```markdown
# Titre H1

## Titre H2

### Titre H3

Paragraphe au format **markdown**.

* Je
* Suis
* Une
* Liste

> Blockquote pour donner des indications de lecture sur la carte.
```

_Aperçu :_

![Bloc de texte au format markdown](pictures/storytool-text.png)

> Note : Les blocs de citation sont généralement utilisés pour mettre en avant des explications sur la carte et faciliter sa lecture par l'utilisateur.

Quelques options sont disponibles dans le coin supérieur droit du bloc :

* **Aide :** Permet d'ouvrir une fenêtre de rappels sur la syntaxe markdown supportée par l'éditeur.

* **Réduire :** Permet de réduire la taille du bloc en masquant l'aperçu du texte. Pratique pour réordonner les éléments.

* **Paramètres :** Permet de supprimer le bloc.

> Note : D'autres paramètres sont en cours de développement comme la possibilité de dupliquer un bloc.

#### Bloc d'image

Les blocs d'image permettent à un utilisateur d'importer sur le serveur une image et de l'ajouter à sa carte narrative. Les formats supportés sont .jpg, .jpeg, .png et .gif et les fichiers doivent peser moins de 500 Mo.

![Bloc d'image](pictures/storytool-picture.png)

* **Le bouton "Parcourir"** permet d'aller chercher une image dans son ordinateur et de l'envoyer au serveur.

* **Un aperçu de l'image** est généré dès que celle-ci est importée. Si une erreur a lieu lors de l'import, alors un message d'erreur apparaît à cet endroit.

* **La légende** figure en bas de l'image et permet d'ajouter des informations sur celle-ci. Il suffit de cliquer sur le texte de la légende pour l'éditer.

> Note : Il n'y a actuellement aucune sécurité qui force l'utilisateur à définir une légende pour son image, mais cela reste vivement conseillé (valeur par exemple nécessaire pour pouvoir afficher l'image en plein écran lors de la lecture d'une carte narrative).

### Carte du chapitre

L'éditeur de la carte du chapitre permet de régler l'emprise cartographique et les couches de données associées au chapitre.

* **Emprise de la vue :** Définit l'emprise cartographique associée au chapitre. Dans l'exemple, nous avons choisi la Guadeloupe. Le fond de carte sélectionné est aussi visible sur cette miniature, mais pas les couches de données. **L'emprise cartographique est interactive :** l'utilisateur peut directement se déplacer et régler le niveau depuis la miniature, sans avoir à taper manuellement les coordonénes du centre et le niveau de zoom.

* **Centre :** Les coordonnées du centre de la vue cartographique.

* **Zoom :** Le niveau de zoom de la vue cartographique.

> Note : Comme l'aperçu est très petit par rapport à la carte finale, il est conseillé de toujours zoomer un peu plus dans l'éditeur.

* **Fond :** Correspond au fond de carte souhaité pour illustrer ce chapitre parmi ceux disponibles dans l'application (cf. [Fonds de Carte](./Interface#Fonds-de-carte)).

* **Couches :** Correspond aux couches souhaitées pour illustrer ce chapitre parmi celles disponibles dans l'application (cf. [Couches](./Interface#Couches)).
  * cliquer sur le `+` pour ajouter une couche
  * sélectionner la couche souhaitée dans la liste déroulante
  * cliquer sur les paramètres ![Paramètres](pictures/icon-parameters.png) pour retirer la couche de la liste

> Note : L'ordre dans lequel sont ajoutées les couches n'impacte pas leur ordre d'affichage dans l'application. Celui-ci est défini par [la propriété zIndex](./Administrator-interface#Ajouter-une-source).

> Note : Les couches ne sont pas visibles sur l'emprise cartographique, mais le sont dans l'onglet [Aperçu](#Aperçu).

## Aperçu

Il est possible de générer un aperçu de la carte narrative depuis l'éditeur pour vérifier sa mise en page et son bon fonctionnement.

![Onglet "Aperçu"](pictures/storytool-preview.png)

> Note : Les couches apparaîssent dans l'aperçu, de même que la légende associée et le fond de carte sélectionné.

Le volet de gauche permet de consulter la carte narrative en faisant défiler le contenu avec la molette de la souris (_scroll_). La barre d'outils en haut permet d'ajuster la taille de la police et la largeur de la zone de texte.

À droite de l'écran, la carte interactive se met à jour (emprise, niveau de zoom, fond de carte, couches) au fur et à mesure que les chapitres défilent pour illustrer le propos.

Plus d'informations sur la consultation des cartes narratives dans [la présentation des fonctionnalités de NAMO GeoWeb](./Interface#Cartes-narratives).

## Publier

Le dernier onglet permet de contrôler le status d'une carte narrative ("Brouillon", "En attente de publication", "Publiée").

* Seul le propriétaire d'une carte a la possibilité de la faire passer au statut de "Brouillon".

* Seul un administrateur ou un éditeur a la possibilité de la faire passer au statut "Publiée".