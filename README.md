# KUBIX

Eine eigene Startseite für Fire TV: große Kacheln, vier Designs, Uhr und Wetter. Auf Wunsch mit Filmen und Serien aus Plex, Emby oder Jellyfin.

**Geräte:** Fire TV Sticks und Cubes mit Fire OS 6, 7 oder 8. Neuere Sticks mit Vega OS gehen nicht. Getestet ist bisher der Fire TV Cube (2022).

## Installieren mit Windows-PC (empfohlen)

Nur so lässt sich auch die Home-Taste auf KUBIX legen.

1. Am Fernseher: Einstellungen > Mein Fire TV > Info, siebenmal auf den Gerätenamen drücken.
2. Zurück, Entwickleroptionen öffnen und **ADB-Debugging** einschalten.
3. Unter Info > Netzwerk die IP-Adresse ablesen.
4. Am PC [KUBIX-einrichten.bat](https://github.com/PepeSus123/kubix/releases/latest/download/KUBIX-einrichten.bat) laden und doppelklicken. Windows warnt bei unbekannten Dateien: „Weitere Informationen“, dann „Trotzdem ausführen“.
5. IP-Adresse eintippen und die Abfrage am Fernseher bestätigen.
6. Am Fernseher dem Assistenten folgen. Danach ADB-Debugging wieder ausschalten.

Die Datei lädt ADB direkt von Google und KUBIX von dieser Seite.

## Installieren ohne PC

1. Die App **Downloader** aus dem Amazon-Store installieren.
2. In den Entwickleroptionen bei „Unbekannte Apps installieren“ den Downloader erlauben.
3. Im Downloader eingeben: `github.com/PepeSus123/kubix/releases/latest/download/KUBIX.apk`

KUBIX öffnest du dann über „Meine Apps“. Die Home-Taste führt weiter zu Amazon, Standby und Sleep-Timer gehen nicht.

## Bedienung

- **OK** öffnet, **Menü** oder langes OK bearbeitet eine Kachel.
- Einstellungen > *Mit dem Handy einrichten* zeigt einen QR-Code für bequemes Einrichten.
- Neue Versionen meldet KUBIX selbst. Installiert wird erst nach Bestätigung.

## Entfernen

Zuerst in KUBIX *Home-Taste übernehmen* ausschalten, dann die App deinstallieren.

## Gut zu wissen

- KUBIX sammelt keine Daten. Es verbindet sich nur mit deinem Filmdienst, mit Open-Meteo für das Wetter und mit GitHub für Updates.
- Ein privates Projekt ohne Gewähr. Es gehört nicht zu Amazon, Plex, Emby oder Jellyfin.
