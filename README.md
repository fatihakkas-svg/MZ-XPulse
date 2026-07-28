# XPulse

Mobile-first Alltags- und Fortschritts-App für Schule, Sport, Fokus, Ordnung und Gewohnheiten. Läuft komplett im Browser, speichert alle Daten lokal (`localStorage`) – keine Anmeldung, keine Cloud, keine persönlichen Daten auf einem Server.

## Struktur

Statische Single-Page-App, keine Build-Schritte nötig:

- `index.html` – die gesamte App (React 18, inline eingebettet, keine externen Requests)
- `manifest.json` – Web-App-Manifest fürs Installieren
- `icons/`, `apple-touch-icon.png`, `favicon.png` – App-Icons

## Deployment (Vercel)

Das Projekt braucht keine Build-Konfiguration – `index.html` liegt im Root und wird als statische Seite ausgeliefert. Beim Import in Vercel als Framework „Other“ wählen (oder Auto-Erkennung), Build- und Output-Einstellungen leer lassen.

## Zum iPhone-Homescreen hinzufügen

1. Deployte URL in Safari öffnen
2. Teilen-Symbol → „Zum Home-Bildschirm“
3. App öffnet sich danach im Vollbild ohne Safari-Oberfläche

Hinweis: Das ist ein Homescreen-Icon mit Vollbild-Ansicht (Progressive Web App), kein natives iOS-Homescreen-Widget – Apple erlaubt Widgets nur für native Apps bzw. Kurzbefehle.

## Noten-App (`/noten`)

Eigenständige zweite App im selben Repo, unabhängig von XPulse: Fächer anlegen, Noten (1–6) eintragen, Durchschnitt pro Fach und Gesamt-Zeugnisschnitt sehen. Gleicher Aufbau wie XPulse (eine `index.html`, React inline, `localStorage`, keine externen Requests), aber eigener Speicherbereich, eigenes Manifest und eigenes Homescreen-Icon unter `/noten/`.
