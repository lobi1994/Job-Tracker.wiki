# Einrichtung, Versionen und Ausblick

## Eigene Kopie einrichten

Etwa 15 Minuten, du brauchst ein Google-Konto. Die ausführliche Anleitung mit allen Schritten steht in [ANLEITUNG.md](https://github.com/lobi1994/Job-Tracker/blob/main/ANLEITUNG.md). Kurz:

1. Neue Google-Tabelle anlegen.
2. Unter Erweiterungen, Apps Script den Inhalt von `google/Code.gs` einfügen. Zeitzone Berlin.
3. Tabelle neu laden, im Menü „Careerway“ den Punkt „Einrichten“ wählen und die Berechtigungen bestätigen.
4. Als Web-App bereitstellen, ausführen als „Ich“, Zugriff „Jeder“. Ohne Schlüssel kann trotzdem niemand etwas lesen.
5. Über „App-Link anzeigen“ den Einrichtungs-Link öffnen und die Seite zum Home-Bildschirm legen.
6. Den Kurzbefehl „Job speichern“ einrichten.

## Versionen

App und Skript teilen eine Versionsnummer (Haupt.Funktion.Korrektur). Jeder Eintrag im [CHANGELOG](https://github.com/lobi1994/Job-Tracker/blob/main/CHANGELOG.md) sagt, ob das Skript neu bereitgestellt werden muss.

Meilensteine:

| Version | Inhalt |
|---|---|
| 1.0 | Erste Liste mit Status und Tabelle als Speicher |
| 1.6.36 | Sicherheit: Schlüssel aus der Adresszeile, Schutz vor Formeln |
| 1.6.37 | Sofort speichern, auch ohne Netz |
| 1.6.38 | Schneller Start aus dem Gerätespeicher |
| 1.6.41 | Nachfassen, Termine, Statistik, Gesprächsvorbereitung |
| 1.6.42 | Warnung, wenn ein Job bereits gespeichert ist |
| 1.6.44 | Skill-Lücken bearbeiten |
| 1.6.47 | ATS-Bewertung mit Apple Intelligence |
| 1.6.50 | Mail-Hinweis sofort beim Öffnen |
| 1.6.52 bis 1.6.54 | Ansprechperson und Gehalt oben in der Anzeige |
| 1.6.55 | Demo zeigt Ansprechperson und Gehalt |

## Entwicklung

```
npm install
npm test
```

Vor jeder Veröffentlichung müssen alle Tests grün sein. Bei Änderungen an der Oberfläche wird zusätzlich der Demo-Modus bei 320 und 390 Pixel Breite geprüft, in Deutsch und Englisch.

## Ausblick

1. Erinnerungen ans Nachfassen als Mitteilung
2. Mehr Statistik und ein CSV-Export
3. Zweispaltiges Layout am Desktop
