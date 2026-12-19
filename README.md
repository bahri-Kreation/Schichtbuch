# ⏱️ Schichtbuch

Schlanke Zeiterfassung für Schichtarbeit – direkt im Browser, installierbar als App auf Smartphone und Desktop, funktioniert auch offline.

## Funktionen

- 📅 **Monats- und Jahresansicht** mit Ist-/Soll-Stunden
- ➕➖ **Saldo** für Über- und Minusstunden
- 🌗 Erfassung von **Früh-, Spät- und Nachtschichten** inkl. Nachtstunden
- 🏖️ **Urlaub** und 🤒 **Krankheit** auf einen Blick
- 📄 **Stundenzettel als PDF** exportieren
- 🗓️ Feiertage für **NRW**
- 🌙 Heller und dunkler Modus
- 📱 **Progressive Web App** – installierbar und offline nutzbar (Service Worker)

## Benutzung

**Als App installieren:**
- Android / Chrome: Menü → „App installieren“
- iPhone / Safari: Teilen → „Zum Home-Bildschirm“

**Lokal:** Repository klonen und `index.html` über einen lokalen Webserver öffnen, z. B.

```bash
git clone https://github.com/bahri-Kreation/Schichtbuch.git
cd Schichtbuch
python3 -m http.server 8080
```

## Technik

Reines HTML, CSS und JavaScript ohne Framework · Web App Manifest · Service Worker für Offline-Betrieb.
