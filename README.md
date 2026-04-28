# MatheQuest 🚀

Eine kostenlose, lokal laufende Mathe-Lern-App für die Mittelstufe.
Läuft im Browser auf iPhone, Android und Desktop. Als PWA installierbar.

## Dateien in diesem Ordner

- `index.html` — die komplette App (HTML + CSS + JS in einer Datei)
- `aufgaben.json` — 100 Mathe-Aufgaben (5 Themen × 20 Aufgaben)
- `manifest.json` — macht die App installierbar
- `sw.js` — Service Worker für Offline-Nutzung
- `icon-192.png`, `icon-512.png` — App-Icons

## So deployst du's auf GitHub Pages

1. Neues Repository auf GitHub erstellen, z.B. `mathequest`
2. Alle 6 Dateien hochladen (direkt über die Web-Oberfläche möglich)
3. Repository-Settings → "Pages" → Source: `main` branch, `/ (root)`
4. Warten, bis Deployment läuft
5. URL bekommst du dann z.B. als `https://DEINUSERNAME.github.io/mathequest/`
6. Diese URL dem Schüler schicken → er öffnet sie im Browser → kann sie als App auf den Homescreen legen

## WhatsApp-Nummer

Die Nummer wird **NICHT im Code hinterlegt** (wäre auf GitHub öffentlich sichtbar!).
Stattdessen trägt der Schüler sie beim ersten Start ein, oder später in den Einstellungen.
Sie wird nur lokal im Browser auf seinem Handy gespeichert.

Format: `491234567890` (Ländercode ohne +, keine Leerzeichen).
Leer lassen geht auch — dann öffnet der Teilen-Button WhatsApp mit vorgeschriebenem Text, und der Schüler wählt den Kontakt selbst.

## Aufgaben ergänzen

In `aufgaben.json` einfach weitere Einträge hinzufügen. Format:
```json
{
  "id": "xx99",
  "thema": "bruchrechnen",
  "frage": "Deine Frage?",
  "typ": "multiple",
  "optionen": ["A", "B", "C", "D"],
  "loesung": "B",
  "erklaerung": "So wird's gerechnet..."
}
```
Für Eingabe-Aufgaben: `"typ": "eingabe"` und `optionen` weglassen.
Optional: `"alternativen": ["5/4", "1,25"]` für akzeptierte alternative Schreibweisen.

## Themen-Pool (aktuell)

- 🍕 Bruchrechnen (20)
- 💯 Prozentrechnung (20)
- ⚖️ Gleichungen (20)
- 🔺 Dreisatz (20)
- 📐 Geometrie (20)

Später einfach weitere Themen in `themen` ergänzen und Aufgaben mit dem neuen Theme-Key anlegen.

## Was die App kann

- Tägliche Challenge (2-7 Aufgaben, einstellbar)
- Streak-Tracking wie Duolingo
- Hell-/Dunkelmodus (auto + manuell)
- Sofort-Feedback mit Erklärung bei Fehlern
- Sterne-Bewertung pro Tag
- Statistik pro Thema
- WhatsApp-Teilen an den Nachhilfelehrer
- Läuft offline, speichert alles lokal auf dem Gerät
- Keine Anmeldung, keine Server, kostenlos

## Was die App nicht kann

- Keine echten Push-Nachrichten (wenn die App nicht geöffnet ist)
- Die Browser-Erinnerung funktioniert nur, wenn die App wenigstens einmal am Tag offen war
