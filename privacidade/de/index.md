---
title: "Datenschutzerklärung von Alvor"
---

[Português](../) · [English](../en/) · [Español](../es/) · [Français](../fr/) · **Deutsch** · [Italiano](../it/) · [한국어](../ko/) · [日本語](../ja/) · [繁體中文](../zh-TW/)

# Datenschutzerklärung von Alvor

Zuletzt aktualisiert: 28. Dezember 2026.

Alvor ist eine Widget-App für den Startbildschirm: Sie zeigt Uhrzeit, Wetter und Kalendertermine. Es gibt keine Konten, keine Werbung und keine Analyse- oder Tracking-Tools.

## Was nur auf deinem Gerät bleibt

- Kalender: Wenn du die Berechtigung erteilst, liest Alvor die Termine der nächsten Tage, um sie im Widget anzuzeigen. Die Termine verlassen dein Gerät nie.
- Laufende Musik (optional): Wenn du Benachrichtigungszugriff erlaubst, fragt Alvor Android, welche App spielt sowie Titel, Interpret und Cover, um sie mit Steuerung im Widget anzuzeigen. Es liest, empfängt und speichert keine Benachrichtigungen, und nichts davon verlässt das Gerät.
- Widget-Einstellungen: Themen, Farben und Optionen bleiben nur auf dem Gerät und werden nicht in Cloud-Backups gesichert. Auf Wunsch kannst du eine Sicherung in einer Datei deiner Wahl speichern; sie enthält manuell gewählte Orte, aber keine Termine oder Kalender.
- Letzter bekannter Standort: Position und Ortsname werden auf dem Gerät gespeichert, damit das Widget das Wetter auch bei geschlossener App anzeigen kann.

## Was gesendet wird und wohin

Um die Wettervorhersage anzuzeigen, sendet Alvor auf zwei Nachkommastellen gerundete Koordinaten (ca. 1 km) an diese Dienste, selbst wenn der genaue Standort aktiv ist:

- Open-Meteo (open-meteo.com): Wettervorhersage und Ortssuche. Erhält ungefähre Koordinaten oder den eingegebenen Ortsnamen.
- MET Norway (api.met.no): Ausweich-Vorhersage, falls Open-Meteo ausfällt. Erhält ungefähre Koordinaten.
- IPMA (api.ipma.pt): Wetterwarnungen in Portugal. Erhält keine Daten über dich: Die Warnliste ist öffentlich und für alle gleich.
- AEMET (aemet.es): Wetterwarnungen in Spanien, nur wenn dein angezeigter Ort dort liegt. Ebenfalls eine öffentliche Liste, für alle gleich.
- INMET (apiprevmet3.inmet.gov.br): Wetterwarnungen in Brasilien, nur wenn dein angezeigter Ort dort liegt. Ebenfalls eine öffentliche Liste, für alle gleich.
- NWS (api.weather.gov) in den USA, ECCC (api.weather.gc.ca) in Kanada, DWD (maps.dwd.de) in Deutschland, GeoSphere Austria (warnungen.zamg.at) in Österreich und MET Norway (api.met.no) in Norwegen: Wetterwarnungen, nur wenn das angezeigte Wetter aus diesem Land stammt. Sie erhalten ungefähre Koordinaten, um nur die Warnungen für diesen Ort zu liefern.
- GitHub (github.com): nur in der über GitHub installierten Version, um nach Updates zu suchen und sie herunterzuladen. Erhält keine Daten über dich: Die Versionsliste ist öffentlich und für alle gleich.

Alvor fragt den Standort an und Android lässt dich zwischen genau und ungefähr wählen. Der genaue Standort sorgt für den richtigen Ortsnamen (beim ungefähren verschiebt Android die Position um 2–3 km); für die Vorhersage werden die Koordinaten wie oben gerundet. Alvor nutzt überwiegend die bereits bekannte Position des Handys. Wird eine aktuellere benötigt, fragt es Android, was GPS für wenige Sekunden einschalten kann, es aber nie dauerhaft aktiviert lässt. Auf Wunsch kannst du einen Ort manuell wählen, dann nutzt die App keinen Gerätestandort mehr.

Für den Ortsnamen nutzt Alvor den integrierten Geocoding-Dienst von Android, der von Google bereitgestellt sein kann und die Position so erhält, wie Android sie liefert. Du kannst den im Widget angezeigten Namen auch festlegen.

Wie bei jeder Internetverbindung sehen diese Dienste die IP-Adresse deines Geräts. Alvor sendet ihnen keinerlei persönliche oder Gerätekennungen.

## Was wir nicht tun

- Wir verkaufen oder teilen keine Daten mit Dritten für Werbung.
- Wir erstellen keine Profile und speichern keinen Standortverlauf auf Servern.
- Wir betreiben keine eigenen Server: Auf unserer Seite wird nichts gespeichert.

## Berechtigungen

- Standort (genau oder ungefähr, nach Wahl): für das lokale Wetter und den richtigen Ortsnamen. Bei Ablehnung wählst du den Ort manuell.
- Kalender: um deine Termine im Widget anzuzeigen. Bei Ablehnung zeigt das Widget nur Uhrzeit und Wetter.
- Benachrichtigungszugriff (optional): für den Musikplayer. Android teilt nur Apps mit diesem Zugriff mit, was gerade läuft. Alvor weist Android an, keinerlei Benachrichtigungen zuzustellen. Bei Ablehnung zeigt das Widget keinen Player.
- Genaue Alarme: damit die Widget-Uhr minutengenau bleibt. Bei Ablehnung kann die Uhr leicht nachgehen.
- Internet: zum Abrufen der Wettervorhersage. Ohne Internet erscheint keine Vorhersage.

## Daten löschen

Beim Deinstallieren der App wird alles gelöscht, was sie auf dem Gerät gespeichert hat. Du kannst die Daten auch unter Einstellungen › Apps › Alvor › Speicher löschen.

## Kinder

Alvor richtet sich nicht speziell an Kinder und erhebt von niemandem personenbezogene Daten.

## Änderungen und Kontakt

Wenn sich diese Richtlinie ändert, wird die neue Version hier mit aktualisiertem Datum veröffentlicht.

Kontakt: rickpintodev@gmail.com
