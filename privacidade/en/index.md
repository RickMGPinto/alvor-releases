---
title: "Alvor Privacy Policy"
---

[Português](../) · **English** · [Español](../es/) · [Français](../fr/) · [Deutsch](../de/) · [Italiano](../it/) · [한국어](../ko/) · [日本語](../ja/) · [繁體中文](../zh-TW/)

# Alvor Privacy Policy

Last updated: December 28, 2026.

Alvor is a home screen widget app: it shows the time, weather and calendar events. It has no accounts, no ads, and no analytics or tracking tools.

## What stays only on your device

- Calendar: if you grant permission, Alvor reads upcoming events for the next few days to display them in the widget. Events never leave your device.
- Now playing (optional): if you grant notification access, Alvor asks Android which app is playing, along with the track title, artist and artwork, to display them in the widget with controls. It does not read, receive or store your notifications, and none of this leaves your device.
- Widget settings: themes, colors and options are stored only on your device and are excluded from cloud backups. If you want, you can save a backup file to a folder of your choice; it includes any manually chosen city, but no events or calendars.
- Last known location: your coordinates and place name are stored on your device so the widget can show the weather even when the app is closed.

## What is sent, and where

To show the weather forecast, Alvor sends coordinates rounded to two decimal places (about 1 km) to these services, even when precise location is enabled:

- Open-Meteo (open-meteo.com): weather forecast and city search. Receives approximate coordinates or the place name you typed.
- MET Norway (api.met.no): fallback forecast if Open-Meteo fails. Receives approximate coordinates.
- IPMA (api.ipma.pt): weather alerts in Portugal. Receives nothing about you: the alert list is public and identical for everyone.
- AEMET (aemet.es): weather alerts in Spain, only if the weather you're viewing is from there. Also a public list, identical for everyone.
- INMET (apiprevmet3.inmet.gov.br): weather alerts in Brazil, only if the weather you're viewing is from there. Also a public list, identical for everyone.
- NWS (api.weather.gov) in the United States, ECCC (api.weather.gc.ca) in Canada, DWD (maps.dwd.de) in Germany, GeoSphere Austria (warnungen.zamg.at) in Austria and MET Norway (api.met.no) in Norway: weather alerts, only if the weather you're viewing is from that country. They receive approximate coordinates, so they can answer with only the alerts for that place.
- GitHub (github.com): only in the version installed from GitHub, to check for and download updates. Receives nothing about you: the list of versions is public and identical for everyone.

Alvor requests location access and Android lets you choose between precise and approximate. Precise is used to get your place name right (with approximate, Android shifts the position by 2 to 3 km); for forecasts, coordinates are always rounded as above. Alvor mainly uses the position your phone already has. If a fresher fix is needed, it asks Android, which may turn on GPS for a few seconds; it never keeps GPS running. If you prefer, choose a city manually and the app stops using device location.

To display the place name, Alvor uses Android's built-in geocoding service, which may be provided by Google and receives the position as given by Android. You can also lock the name shown on the widget.

As with any internet connection, these services see your device's IP address. Alvor does not send them any personal or device identifier.

## What we don't do

- We don't sell or share data with third parties for advertising.
- We don't build profiles or store location history on servers.
- We don't have our own servers: nothing is stored on our side.

## Permissions

- Location (precise or approximate, your choice): to show the weather where you are and the right place name. If you decline, you can choose a place manually.
- Calendar: to show your events in the widget. If you decline, the widget simply shows the time and weather.
- Notification access (optional): for the music player. Android only tells apps what's playing if they have this access. Alvor asks Android not to deliver any notifications to it. If you decline, the widget simply won't show the player.
- Exact alarms: to keep the widget clock accurate to the minute. If you decline, the clock may lag slightly.
- Internet: to fetch the weather forecast. Without it, the forecast won't appear.

## Deleting your data

Uninstalling the app deletes everything it stored on your device. You can also clear data in Settings › Apps › Alvor › Storage.

## Children

Alvor is not specifically aimed at children and does not collect personal data from anyone.

## Changes and contact

If this policy changes, the new version is published here with an updated date.

Contact: rickpintodev@gmail.com
