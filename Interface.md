##### Table des matières
- [Ecran principal de la carte](#Écran-principal-de-la-carte)
  * [Le menu supérieur](#le-menu-supérieur)
- [Les onglets](#les-onglets)
  * [Zones d'études](#longlet-zones-détude)
  * [Fonds de carte](#longlet-fonds-de-carte)
  * [Couches](#longlet-couches)
  * [Graphiques](#longlet-graphiques)
  * [Carte narrative](#longlet-carte-narrative)
  * [Modélisation](#longlet-modélisation)
- [La carte](#la-carte)
- [La légende « flottante »](#la-légende--flottante)

---

# Écran principal de la carte

L'écran de l'application est divisé en plusieurs sections : une barre de menu supérieure, une barre de menus à gauche de l'écran, un onglet déplié depuis cette barre de menu, la carte et la légende.

## Le menu supérieur

* **Accueil :** Permet de retourner sur la page d'accueil ou de l'ouvrir dans un nouvel onglet. Fonctionne aussi en cliquant sur le logo de l'application (coin supérieur droit).

* **A propos :** Ouvre une fenêtre modale par-dessus la carte pour donner des informations sur celle‑ci.

* **Contribution :** Accès à l'[outil de contribution](./Storytool-interface) pour rédiger (contributeur) et gérer (administrateur et éditeur) les cartes narratives.

* **Administration :** Accès à l'[interface d'administration](./Administrator-interface) pour gérer les rôles des utilisateurs (administrateurs), les couches de données affichées dans l'application et les collections des cartes narratives (administrateurs et éditeurs).

* **Aide :** Affiche un rapide tutoriel d'aide de prise en main de la carte pour l'utilisateur.

* **Se connecter :** Bouton permettant à un utilisateur inscrit de s'authentifier sur l'application pour pouvoir accéder aux fonctionnalités d'administration et de contribution.

* **S'inscrire :** Bouton permettant à un utilisateur de s'inscrire sur le site pour pouvoir s'authentifier par la suite (voir la page [Devenir contributeur](./Become-a-contributor)).

# Les onglets

Ce menu regroupe les fonctionnalités installées pour cette carte. Cliquer sur un outil déplie l'onglet contenant les options associées. Cliquer une nouvelle fois sur l'outil actif ou sur la flèche en haut à droite de l'onglet permet de le replier pour optimiser l'espace alloué à la carte.
Divers boutons d'information `(i)` sont présents sur ces onglets. Cliquez-dessus pour obtenir des informations sur les éléments associés.

## L'onglet "Zones d'étude"

Les "Zones d'études" sont des raccourcis sous forme de miniatures cartographiques pour zoomer sur des zones d'intérêt. Elles sont définies par les administrateurs de l'application. Cliquer sur l'une de ces miniatures ajustera instantanément le centre et le niveau de zoom de la carte pour qu'ils correspondent à la zone d'étude souhaitée.

> Vous pouvez en voir un exemple dans [la plateforme du projet RestEAUr'Lag](https://resteaur-lag.teledetection.fr/) qui permet de zoomer rapidement sur la Méditerranée, la lagune de Biguglia (Corse), l'est de l'Occitanie, l'étang de l'Or et les étangs palavasiens qui sont les lagunes étudiées au cours du projet.

> Note : Ils n'est pour le moment pas possible d'éditer les zones d'études depuis l'interface administrateur. La fonctionnalité sera ajoutée dans de prochains développements.

## L'onglet "Fonds de carte"

Une série de miniatures permettent d'avoir un aperçu des différents fonds de carte disponibles. Les fonds de carte sont des couches uniques (on ne peut en afficher qu'un à la fois) qui représentent le territoire sans hiatus et par-dessus lequel afficher les données. Les accès aux fonds de cartes suivants sont configurés par défaut dans l'application : le fond de carte Standard d'OpenStreetMap (Standard), l'imagerie ESRI (World Imagery) et la carte topographique ESRI (World Topographic map). Les administrateurs de l'application ont la possibilité d'ajouter de nouveaux fonds de carte.

> Note : Ils n'est pour le moment pas possible d'éditer les fond de carte depuis l'interface administrateur. La fonctionnalité sera ajoutée dans de prochains développements.

## L'onglet "Couches"

Les couches de données disponibles sont classées par thématiques (définies dans l'[interface administrateur](./Administrator-interface) par les administrateurs ou les éditeurs). Il est possible de déployer / replier ces thèmes en cliquant dessus pour masquer les couches associées.

Les flèches à gauche du nom des couches permettent de masquer ses widgets (opacité, légende) et d'alléger l'interface au besoin.

Cocher la case associée à une couche de données géographiques permet de l'afficher sur la carte, et cliquer à nouveau permet de la masquer.

Le bouton `(i)` à droite du nom de la couche permet d'obtenir ses métadonnées ou, le cas échant, le lien vers son fournisseur.

Il est possible de faire varier l'opacité de chacune des couches. Certaines disposent d'autres fonctionnalités, appelées "widgets". Pour le moment, seuls l'affichage de la légende et le curseur d'opacité des couches sont optionnels, mais d'autres sont en cours de développement comme la possibilité de faire varier une sérieu temporelle.

> Note : Vous pouvez vous rendre sur [la plateforme du projet RestEAUr'Lag](https://resteaur-lag.teledetection.fr/) pour avoir un aperçu des widgets "série temporelle" (couches Démographie et Occupation du sol aux alentours de Mauguio) ou "niveau de légende "couche Occupation du sol aux alentours de Mauguio).

La légende pour chaque couche affichée sur la carte est répliquée dans le cadre de légende à droite de l'écran.

## L'onglet "Graphiques"

> Note : L'onglet fonctionne à partir de couches WMS qui ne sont pas encore officiellement supportées par NAMO GeoWeb. Comme il est encore à l'état de développement, il n'est pas activé par défaut dans une nouvelle installation.

On retrouve dans cet outil les graphiques associés aux couches affichées sur la carte. Cet outil est encore en cours de développement pour le rendre accessible à des administrateurs non développeurs.

> Note : Vous pouvez vous rendre sur [la plateforme du projet RestEAUr'Lag](https://resteaur-lag.teledetection.fr/) pour avoir un aperçu du fonctionnement de cet onglet pour le moment. Au moment de la rédaction de cette documentation le seul graphique disponible est celui représentant l'évolution de la population par commune au cours du temps. Pour y accéder, la couche "Population par année de recensement" de la catégorie "Démographie" doit être affichée sur la carte depuis l'onglet "Couches". Cliquer sur une des communes pour lesquelles la population est représentée permet d'afficher l'évolution de sa démographie sur le graphique.

## L'onglet "Carte narrative"

La carte narrative propose une série d'histoire à découvrir. Celles-ci sont classées par collections qui peuvent être repliées en cliquant sur leur titre afin de rendre l'interface plus lisible.

Cliquer sur le titre d'une histoire permet d'entrer en mode lecture. Le contenu de l'histoire soit du texte et divers médias est affiché dans l'onglet du menu, et la carte se met à jour au fur et à mesure que le texte défile pour illustrer le propos (faire défiler avec la molette de la souris). Une barre d'outils est mise à la disposition de l'utilisateur pour lui permettre de régler la largeur de la zone de texte ainsi que d'ajuster la taille de la police utilisée.

La bibliothèque des cartes narratives est alimentée par les contributeurs de l'application. Il vous est possible de demander un accès aux administrateurs d'une plateforme NAMO GeoWeb si vous souhaitez y publier vos propres cartes narratives (voir la page [Devenir contributeur](./Become-a-contributor)).

## L'onglet "Modélisation"

> Note : Il s'agit pour le moment d'une preuve de concept. Comme il est encore à l'état de développement, il n'est pas activé par défaut dans une nouvelle installation.

Cet outil propose de créer un modèle selon de cadre conceptuel DPSIR à partir des couches de données qui sont affichées sur la carte. Comme il s'agit d'une fonctionnalité en cours de développement, **il n'est pour le moment pas accessible par défaut dans l'application** mais vous pouvez le rencontrer sur certains démonstrateurs comme [la plateforme NAMO GeoWeb du projet RestEAUr'Lag](https://resteaur-lag.teledetection.fr/).

# La carte

La carte est au cœur de l'application puisque c'est elle qui permet de représenter la donéne géographique. Tous les outils (voir les différents onglets présentés ci-dessus) sont dépendants de l'affichage cartographique.

La carte est interactive : il est possible de la déplacer avec un clic maintenu de la souris (_pan_) et de régler de niveau de zoom soit avec la molette de la souris (en conservant le curseur dans l'emprise de la carte) soit en utilisant les boutons dans le coin supérieur droit de la carte.

L'outil "marqueur" situé à gauche des boutons de zoom permet de placer, éditer et supprimer des marqueurs sur la carte. Ceux-ci ne sont pas enregistrés et disparaîssent à chaque rechargement de la carte. **Leur but est de permettre de marquer plusieurs points d'intérêt potentiels lors d'une animation utilisant la plateforme NAMO comme outil.** 

> Note : À terme, il sera possible pour un utilisateur authentifié sur la plateforme de conserver ses marqueurs d'une session à une autre mais ce n'est pas le cas pour le moment. Gardez cela en tête au moment de placer des marqueurs sur la carte lors de votre consultation.

Enfin, on trouve dans le coin inférieur droit l'échelle de la carte et les mentions légales des fonds de cartes qui sont affichés.

# La légende « flottante »

Ce qu'on appelle la « légende flottante » est la légende qui apparaît dans l'emprise de la carte dès qu'au moins une couche est affichée. Pour la faire apparaître, vous devez donc sélectionner une couche à afficher dans l'onglet « Couches » ou bien consulter une carte narrative qui utilise des couches.

> Note : L'intérêt principal de cet outil est que l'utilisateur a en permanence la légende de sa carte sous les yeux, et ce quel que soit l'onglet dans lequel il navigue. Cette légende est aussi pratique dans le cas d'une capture d'écran.