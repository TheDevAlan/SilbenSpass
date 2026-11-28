# 🎉 SilbenSpaß

Ein fröhliches Partyspiel für Handy und Browser – ganz ohne Installation.

### 👉 [Jetzt spielen: thedevalan.github.io/SilbenSpass](https://thedevalan.github.io/SilbenSpass/)

![SilbenSpaß – Startseite, Spielrunde und BUMM-Screen](docs/screenshot.png)

Einfach den Link auf dem Handy öffnen. Wer möchte, kann das Spiel als App installieren:
- **Android (Chrome):** Menü ⋮ → „App installieren“
- **iPhone (Safari):** Teilen-Symbol → „Zum Home-Bildschirm“

## So wird gespielt

1. **Runde starten** – die App zeigt eine Silbe (z. B. `SCH`) und wo sie im Wort stehen soll: *am Anfang*, *am Ende* oder *irgendwo im Wort*.
2. Wer das Handy hält, nennt ein passendes Wort und gibt das Handy schnell weiter.
3. Der Timer tickt immer schneller … bis es **BUMM!** macht. Wer das Handy dann hält, verliert die Runde.

## Einstellungen

- **Schwierigkeit:** leicht, schwer oder gemischt
- **Timer:** kurz (10–30 s), normal (15–60 s), lang (30–90 s)
- **Ton** und **Vibration** an/aus

## Technik

- Eine einzige `index.html` ohne Abhängigkeiten oder Build-Schritt
- Installierbar als Progressive Web App (Manifest und Service Worker) und offline spielbar
- Töne kommen live aus der Web Audio API, es gibt keine Audiodateien

## Lokal starten

```bash
npx serve .
# oder
python -m http.server
```

Danach `http://localhost:8000` (bzw. den angezeigten Port) im Browser öffnen.
