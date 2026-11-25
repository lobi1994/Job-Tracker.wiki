# Sicherheit und Datenschutz

## Wo die Daten liegen

Nur in deinem Google-Konto: in der Tabelle, optional in Gmail und Drive. Careerway hat keinen eigenen Server.

## Zugriff

1. Das Apps Script ist öffentlich erreichbar, aber ohne Schlüssel liest und ändert es nichts.
2. Der Schlüssel ist zufällig und 24 Zeichen lang. Er steht im Skript, nicht im Repository.
3. Im Browser wird der Schlüssel nach dem Einrichten aus der Adresszeile entfernt, damit er nicht in Screenshots, im Verlauf oder im Teilen-Menü landet.
4. Über das Tabellenmenü lässt sich jederzeit ein neuer Schlüssel erzeugen.

## Schutz vor Fehlern und Missbrauch

1. Text aus Webseiten und Mails, der mit „=“ oder „+“ beginnt, wird nicht als Formel ausgeführt.
2. Links werden nur geöffnet, wenn sie mit http oder https beginnen.
3. Die Lebenslauf-Suche in Drive findet nur Dateien, die bei einem Job als CV-Datei eingetragen sind.
4. Schreibzugriffe laufen unter einer Sperre, damit zwei gleichzeitige Änderungen sich nicht überschreiben.

## Öffentliches Repository

Im Repository stehen keine Schlüssel, keine Tabellen- oder Drive-Kennungen, keine Skript-Links und keine Firmen aus echten Bewerbungen. Die Demo nutzt erfundene Daten.

## Mails und Dritte

Der Gmail-Abgleich ist optional. Das Skript liest nur, um Statusvorschläge zu machen. Wenn du Apple Intelligence im Kurzbefehl nutzt, geht der Anzeigentext an Apples Private Cloud Compute, sonst an keinen Dritten.
