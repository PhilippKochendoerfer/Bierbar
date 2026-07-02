# Bierbar Kasse

Eine minimalistische Webapp zur Preisberechnung für deine Bierbar.

## Features

- **Bier raus**: +8,50 €
- **Krug zurück**: -5,00 €
- **Softdrink raus**: +4,50 €
- **Flasche zurück**: -2,00 €

## Starten

```bash
docker-compose up -d
```

Die Webapp ist dann verfügbar unter: **http://localhost:8080**

## Stoppen

```bash
docker-compose down
```

## Funktionen

- Automatische Summenberechnung
- Auflistung aller Einträge
- Rückgängig-Funktion (letzten Eintrag entfernen)
- Zurücksetzen der gesamten Kasse
- Responsive Design für mobile Geräte
- Funktioniert komplett ohne Backend
