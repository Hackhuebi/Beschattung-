# Beschattung

Home-Assistant-Add-on für Raffstores, Rollläden und Galeriefenster, in derselben Optik wie die Wildkammer
und fürs iPhone gebaut: Übersicht mit Zählern und „Alle auf / Alle zu / Lamellen“, darunter je Raum
ein Reiter mit Reglern für Höhe und Lamellen. Eigene App mit eigenem Eintrag in der Seitenleiste.

## Installieren

**Über GitHub:** Einstellungen → Add-ons → Add-on-Store → ⋮ → Repositories →
`https://github.com/Hackhuebi/Beschattung-` hinzufügen → **Beschattung** installieren und starten.

**Lokal per Samba:** Ordner `beschattung` nach `\\<Home Assistant>\addons` kopieren →
Add-on-Store → ⋮ → Nach Updates suchen → unter „Lokale Add-ons“ installieren.

Danach „In Seitenleiste anzeigen“ einschalten.

## Räume anpassen

Räume und Rollos stehen in `beschattung/app/raeume.py`. Eigene Aufteilung ohne Update:
`/config/beschattung.yaml` anlegen (Aufbau siehe `BEISPIEL` in derselben Datei) und das Add-on neu starten.

## Tests

`python -m pytest`
