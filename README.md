# Garten Flo · Büro

Büro-App für das Gartenpflege-Kleingewerbe „Garten Flo“. Die ganze App ist eine einzige HTML-Datei, läuft im Browser auf iPhone und Mac und speichert alle Daten nur auf dem jeweiligen Gerät.

Aktueller Stand: **Version 5.9.0**

## Aufruf

- App: <https://flohoecherl-star.github.io/kleingewerbe/buero.html>
- Startseite (gleiche App): <https://flohoecherl-star.github.io/kleingewerbe/>
- Datenschutzinformation für Kunden: <https://flohoecherl-star.github.io/kleingewerbe/datenschutz.html>

Auf dem iPhone in Safari öffnen, dann Teilen › „Zum Home-Bildschirm“. Die App startet danach wie eine normale App und funktioniert auch offline.

## Funktionen

- **Aufträge** und **Pflegekalender** mit wiederkehrenden Arbeiten
- **Kunden** mit Anschrift und Entfernung (über OpenStreetMap)
- **Angebote und Rechnungen** als PDF, E-Rechnung (ZUGFeRD/XRechnung), Zahlungserinnerung und Mahnungen
- **Leistungskatalog** mit Standardpositionen, z. B. „An- und Abfahrt inkl. Verschleiß und Betriebskosten“
- **Ausgaben und Belege** mit Belegfotos, Kassenbuch, EÜR-Übersicht
- **Fahrtenbuch**: Losfahren mit km-Stand, Erledigt je Kunde, Zurück mit km-Stand, abgerechnet mit 0,30 €/km
- Arbeitsstunden, Stoppuhr, Wetter, Kalender-Export, Import aus CSV
- Heller und dunkler Modus

## Daten und Sicherung

**Alle Daten liegen nur lokal im Browser des Geräts** (localStorage/IndexedDB). Es gibt keinen Server und keinen Abgleich zwischen iPhone und Mac. Das heißt:

- Wer den Browserverlauf bzw. die Website-Daten löscht, das Gerät verliert oder zurücksetzt, verliert die Daten.
- Regelmäßig unter **Mehr › Daten & Sicherung** eine vollständige Sicherung (ZIP mit Daten, Rechnungs-PDFs und Belegfotos) erstellen und außerhalb des Geräts ablegen, z. B. in iCloud. Die App erinnert daran.
- Wiederherstellen: **Mehr › Sicherung laden** und die ZIP-Datei wählen.
- Um Daten vom iPhone auf den Mac zu bringen, dort die Sicherung laden.
- Rechnungen und Belege 8 Jahre aufbewahren, gerechnet ab Ende des Kalenderjahres.

In dieses Repository gehören **keine Kundendaten und keine Sicherungsdateien**. Das Repository ist öffentlich.

## Dateien

| Datei | Zweck |
|---|---|
| `buero.html` | Die App |
| `index.html` | Kopie von `buero.html`, damit die Startadresse die App öffnet |
| `datenschutz.html` | Datenschutzinformation für Kunden |
| `manifest.webmanifest`, `icon-*.png` | Name und Symbol für den Home-Bildschirm |
| `sw.js` | Service Worker für den Offline-Betrieb |
| `tests/`, `package.json` | Automatische Tests (`npm test`, Playwright) |

## Neue Version einspielen

Neue Versionen kommen als Pull Request ins Repository, nicht als ZIP.

1. Pull Request in der GitHub-App oder auf github.com öffnen.
2. Warten, bis die Prüfung „Tests“ grün ist.
3. „Merge pull request“ und dann „Confirm merge“ tippen.
4. Nach etwa ein bis zwei Minuten ist die neue Version über GitHub Pages online.
5. App einmal ganz schließen und neu öffnen. Zeigt sie noch die alte Version, die Seite in Safari neu laden.

Beim Update bleiben die Daten auf dem Gerät erhalten. Vor größeren Updates trotzdem eine Sicherung erstellen.
