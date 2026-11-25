# Architektur

```
iOS-Kurzbefehl ---+
                  |  HTTPS POST mit Schlüssel
Web-App ----------+----------------------->  Google Apps Script  -->  Google-Tabelle
(GitHub Pages,                               (Web-App)               Tabs: Bewerbungen,
 eine statische Seite,                            |                        Anzeigen,
 Service Worker)                                  +-- Gmail (optional)     Profil,
                                                  +-- Drive (optional)     Profiltext,
                                                                           Lernplan
```

## Die Teile

1. **Web-App** (`index.html`): eine einzige Datei mit HTML, CSS und Vanilla-JavaScript. Kein Build, kein Framework. Deutsch mit einer Übersetzungsschicht ins Englische.
2. **Service Worker** (`sw.js`): startet die App aus dem Gerätespeicher. Der Cache-Name steigt bei jeder App-Änderung um eins, damit Geräte die neue Version laden.
3. **Apps Script** (`google/Code.gs`, `google/Mail.gs`): das Backend auf der eigenen Tabelle. Es nimmt Aufrufe per POST an, prüft den Schlüssel, liest und schreibt die Tabelle.
4. **Google-Tabelle**: die Datenbank. Die Spalten werden an ihren Namen erkannt, die Reihenfolge ist egal.
5. **Kurzbefehl** (`kurzbefehle/`): speichert eine Anzeige aus Safari oder LinkedIn.
6. **Gmail und Drive**: optional. Gmail liefert Statusvorschläge, Drive hält angepasste Lebensläufe.

## Die Tabs

| Tab | Inhalt |
|---|---|
| Bewerbungen | Eine Zeile pro Job: Firma, Stelle, Ort, Status, Termine, Gehalt, Link, Notizen, ID |
| Anzeigen | Voller Text der Stellenanzeige zu jeder ID |
| Profil | Deine Skills mit Art (Hard oder Soft Skill) und Hinweis |
| Profiltext | Bausteine deines Lebenslaufs, Grundlage für die ATS-Rechnung |
| Lernplan | Lernwege zu Skill-Lücken |

## Ablauf beim Speichern einer Anzeige

1. Im Safari auf die Anzeige gehen, Kurzbefehl „Job speichern“ starten.
2. Der Kurzbefehl schickt Link und Text mit dem Schlüssel ans Apps Script.
3. Das Skript prüft den Schlüssel und ob der Job bereits gespeichert ist. Wenn nicht, legt es die Zeile an. Dann speichert es den Text im Tab „Anzeigen“.
4. Die App zeigt die Anzeige gegliedert, zieht Skills heraus und sucht Ansprechperson und Gehalt.

## Tests

`npm test` lädt die App in jsdom und prüft die Funktionen. Die Tests laufen auch in GitHub Actions.
