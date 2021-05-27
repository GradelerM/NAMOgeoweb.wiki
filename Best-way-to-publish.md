# Publier ses couches

La particularité des cartes narratives produites dans NAMO GeoWeb est qu'elles sont illustrées par des couches de données récupérées sous forme de flux WMS. Il ne s'agit donc pas d'afficher une série de marqueurs et de photographies sur la carte mais bien de représenter de la données spatiale. On peut par exemple penser à l'occupation du sol ou encore des flux représentés par des flèches.

Comme précisé ci-dessus, NAMO GeoWeb s'appuie sur la lecture de **flux WMS** ce qui signifie qu'à partir du moment où une couche de données est servie sous cette forme, elle est lisible par la plateforme et intégrable à une carte narrative.

## Utiliser une IDG existante

Le plus simple et de s'appuyer sur les infrastructures de données géographiques (IDGs) existantes pour réupérer les couches qu'elles mettent à disposition (la manipulation est expliquée dans la section sur l'[interface administrateur](./Administrator-interface)).

> Note : Pour le moment, NAMO GeoWeb ne peut lire et afficher que des couches WMS à partir d'une requête getCapabilities en version 1.3.0. Le support pour les versions plus anciennes et pour les couches WFS est encore en cours de développement et uniquement présent à l'état de preuve de concept dans certaines instances de NAMO.

## Publier mes couches avec LizMap

Si vous souhaitez publier vos propres couches de données géographiques, plusieurs possibilités s'offrent à vous, à conditions que vous ayiez la possibilité d'héberger un serveur cartographique. On peut notamment citer l'utilisation de [GeoServer](http://geoserver.org/) ou encore [GeoNode](https://geonode.org/), mais nous conseillons plutôt l'utilisation de [LizMap](https://www.lizmap.com/) qui simplifie la stylisation et la publication des couches, notamment pour un utilisateur familier avec l'utilisation de [QGIS](https://www.qgis.org/fr/site/).

En utilisant cette solution, vous pouvez créer vos cartes et les styliser sous QGIS. Il vous suffit ensuite d'exporter votre projet pour LizMap. L'application vous permettra alors d'obtenir une url getCapabilities que vous n'aurez plus qu'à copier-coller dans NAMO GeoWeb pour pouvoir lire les couches de données. Pour connaître la marche à suivre plus en détails, nous vous conseillons de lire les étapes de la publication d'un projet sur [le site officiel de LizMap](https://www.lizmap.com/).

> Note : NAMO GeoWeb ne supporte pas encore toutes les fonctionnalités proposées par LizMap (2.5D, défilement temporel, etc.).

Une fois vos couches publiées, suivez les indications sur l'utilisation de l'[interface administrateur](./Administrator-interface).