# Fire TV Cube mit Home Assistant

Wenn ich den Fernseher einschalte, öffnet sich auf dem Fire TV Cube von selbst mein Home-Assistant-Dashboard. Von dort starte ich auch die Streaming-Apps.

Stand: 29.12.2026, läuft bei mir. Alle Namen in den Beispielen sind neutral, du musst sie an deine Geräte anpassen.

Alle meine Projekte auf einen Blick: [PROJEKTE.md](https://github.com/Dness5304/ki-gehirn-nas/blob/main/PROJEKTE.md)

![Startseite](bilder/firetv-1-start.jpg)

![Apps](bilder/firetv-2-apps.jpg)

![Infos](bilder/firetv-3-infos.jpg)

![Tonnen](bilder/firetv-4-tonnen.jpg)

Die Werte auf den Bildern sind zum Teil erfunden oder ausgeblendet.

## Was du brauchst

- Home Assistant
- Fire TV mit eingeschaltetem ADB-Debugging (Einstellungen, Mein Fire TV, Entwickleroptionen)
- die Home-Assistant-App auf dem Fire TV
- den Fernseher als eigenes Gerät in Home Assistant, damit das Einschalten erkannt wird

## Einrichten

1. Home-Assistant-App auf dem Fire TV installieren und anmelden.
2. In Home Assistant die Integration „Android Debug Bridge“ hinzufügen und die Anfrage am Fernseher bestätigen.
3. Ein eigenes Dashboard für den Fernseher anlegen, mit großen Kacheln und wenigen Seiten. Meine Seiten heißen Zuhause, Termine, Tonnen, Meldungen, Apps und Infos.
4. Die Automation aus [dashboard-beim-einschalten.yaml](dashboard-beim-einschalten.yaml) übernehmen und die Namen anpassen.

## Was du anpassen musst

| Im Beispiel | Bei dir |
|---|---|
| `media_player.mein_fernseher` | dein Fernseher |
| `media_player.mein_fire_tv` | dein Fire TV aus der ADB-Integration |
| `mein-tv-dashboard/start` | Pfad deines Dashboards |

Das Beispiel nutzt die Minimal-Version der App. Bei der normalen App lässt du `.minimal` am Ende des Paketnamens weg.

## Warum die Automation wartet

Nach dem Einschalten braucht der Cube einen Moment. Startet man die App zu früh, schiebt sich der Amazon-Startbildschirm wieder davor. Deshalb wartet die Automation erst auf den Startbildschirm, öffnet dann die App und prüft nach zehn Sekunden, ob sie noch vorne ist. Wenn nicht, versucht sie es noch einmal.

## Streaming-Apps starten

In [app-starter.yaml](app-starter.yaml) stehen Startbefehle für 13 Apps. Vier davon gehen über `select_source`, die anderen über einen ADB-Befehl. App-Updates können die Startnamen ändern.

## Sicherheit

ADB erlaubt viel Zugriff auf den Fire TV. Nur im eigenen Heimnetz nutzen und den Anschluss nie ins Internet freigeben.

## Wo es hin soll

- Werbe-Apps und unnötige Dienste abschalten, aber nur so, dass man es rückgängig machen kann

Du startest dein Dashboard anders oder kennst einen kürzeren Weg? Schreib gern ein Issue.
