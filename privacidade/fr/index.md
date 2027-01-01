---
title: "Politique de confidentialité d’Alvor"
---

[Português](../) · [English](../en/) · [Español](../es/) · **Français** · [Deutsch](../de/) · [Italiano](../it/) · [한국어](../ko/) · [日本語](../ja/) · [繁體中文](../zh-TW/)

# Politique de confidentialité d’Alvor

Dernière mise à jour : 28 décembre 2026.

Alvor est une app de widgets pour l'écran d'accueil : elle affiche l'heure, la météo et les événements du calendrier. Elle ne contient ni comptes, ni publicité, ni outils d'analyse ou de suivi.

## Ce qui reste uniquement sur votre appareil

- Calendrier : si vous l'autorisez, Alvor lit les événements des prochains jours pour les afficher dans le widget. Les événements ne quittent jamais l'appareil.
- Musique en cours (optionnel) : si vous accordez l'accès aux notifications, Alvor demande à Android quelle app est en lecture, le titre, l'artiste et la pochette pour les afficher dans le widget avec les commandes. Il ne lit, ne reçoit et ne conserve aucune notification, et rien ne quitte l'appareil.
- Paramètres des widgets : thèmes, couleurs et options sont stockés uniquement sur l'appareil et exclus des sauvegardes cloud. Si vous le souhaitez, vous pouvez enregistrer une sauvegarde dans un fichier de votre choix ; il inclut la ville choisie manuellement, mais ni les événements ni les calendriers.
- Dernière position connue : la position et le nom du lieu sont conservés sur l'appareil afin que le widget affiche la météo même lorsque l'app est fermée.

## Ce qui est envoyé, et où

Pour afficher la météo, Alvor envoie des coordonnées arrondies à deux décimales (environ 1 km) à ces services, même lorsque la position exacte est activée :

- Open-Meteo (open-meteo.com) : prévisions météo et recherche de ville. Reçoit des coordonnées approximatives ou le nom que vous avez saisi.
- MET Norway (api.met.no) : prévisions de secours si Open-Meteo échoue. Reçoit des coordonnées approximatives.
- IPMA (api.ipma.pt) : alertes météo au Portugal. Ne reçoit rien vous concernant : la liste des alertes est publique et identique pour tous.
- AEMET (aemet.es) : alertes météo en Espagne, uniquement si la météo affichée s'y trouve. Liste également publique et identique pour tous.
- INMET (apiprevmet3.inmet.gov.br) : alertes météo au Brésil, uniquement si la météo affichée s'y trouve. Liste également publique et identique pour tous.
- NWS (api.weather.gov) aux États-Unis, ECCC (api.weather.gc.ca) au Canada, DWD (maps.dwd.de) en Allemagne, GeoSphere Austria (warnungen.zamg.at) en Autriche et MET Norway (api.met.no) en Norvège : alertes météo, uniquement si la météo affichée est celle de ce pays. Ils reçoivent des coordonnées approximatives, afin de ne renvoyer que les alertes de ce lieu.
- GitHub (github.com) : uniquement dans la version installée depuis GitHub, pour rechercher et télécharger les mises à jour. Ne reçoit rien vous concernant : la liste des versions est publique et identique pour tous.

Alvor demande la position et Android vous laisse choisir entre exacte et approximative. La position exacte sert à afficher le bon nom de localité (avec l'approximative, Android décale la position de 2 à 3 km) ; pour la météo, les coordonnées sont toujours arrondies comme ci-dessus. Alvor utilise surtout la position déjà connue du téléphone. Si une position plus récente est nécessaire, il la demande à Android, qui peut activer le GPS quelques secondes sans jamais le laisser allumé. Si vous préférez, choisissez une ville manuellement et l'app n'utilisera plus la position de l'appareil.

Pour afficher le nom du lieu, Alvor utilise le service de géocodage intégré d'Android, éventuellement fourni par Google, qui reçoit la position telle que fournie par Android. Vous pouvez aussi fixer le nom affiché sur le widget.

Comme pour toute connexion internet, ces services voient l'adresse IP de l'appareil. Alvor ne leur envoie aucun identifiant personnel ou de l'appareil.

## Ce que nous ne faisons pas

- Nous ne vendons ni ne partageons aucune donnée avec des tiers à des fins publicitaires.
- Nous ne créons pas de profils et ne stockons aucun historique de position sur des serveurs.
- Nous n'avons pas de serveurs propres : rien n'est stocké de notre côté.

## Autorisations

- Position (exacte ou approximative, au choix) : pour afficher la météo où vous êtes et le bon nom de lieu. Si vous refusez, choisissez une ville manuellement.
- Calendrier : pour afficher vos événements dans le widget. Si vous refusez, le widget affiche uniquement l'heure et la météo.
- Accès aux notifications (optionnel) : pour le lecteur de musique. Android n'indique le titre en cours qu'aux apps ayant cet accès. Alvor demande à Android de ne lui transmettre aucune notification. Si vous refusez, le widget n'affiche pas le lecteur.
- Alarmes exactes : pour garder l'horloge du widget à la minute près. Si vous refusez, l'horloge peut prendre un peu de retard.
- Internet : pour obtenir les prévisions météo. Sans elle, la météo n'apparaît pas.

## Supprimer vos données

Désinstaller l'app supprime tout ce qu'elle a stocké sur l'appareil. Vous pouvez aussi effacer les données dans Paramètres › Applications › Alvor › Stockage.

## Enfants

Alvor ne s'adresse pas spécifiquement aux enfants et ne collecte aucune donnée personnelle.

## Modifications et contact

Si cette politique change, la nouvelle version est publiée ici avec la date mise à jour.

Contact : rickpintodev@gmail.com
