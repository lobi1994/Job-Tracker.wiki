# Entscheidungen

Zu jeder Entscheidung steht, was gewählt wurde, was dagegen sprach und warum es trotzdem so ist.

## 1. Google-Tabelle als Datenbank

**Entscheidung:** Alle Daten liegen in einer Google-Tabelle im eigenen Konto.
**Warum:** Kein eigener Server, keine Kosten, kein fremder Anbieter. Die Tabelle lässt sich auch von Hand bearbeiten und exportieren.
**Preis dafür:** Die Tabelle ist langsamer als eine echte Datenbank. Darum speichert die App im Hintergrund und zeigt Änderungen sofort an (Entscheidung 5).

## 2. Apps Script als Backend

**Entscheidung:** Ein Google Apps Script auf der Tabelle nimmt alle Aufrufe an.
**Warum:** Es läuft im selben Konto wie die Tabelle, braucht keinen Server und kann Gmail und Drive ohne weitere Anmeldung nutzen.
**Preis dafür:** Eine neue Skript-Version muss von Hand bereitgestellt werden. Darum steht in jedem Changelog-Eintrag, ob das nötig ist.

## 3. Eine einzige HTML-Datei, kein Build

**Entscheidung:** Die ganze App ist eine Datei mit Vanilla-JavaScript.
**Warum:** Kein Build-Schritt heißt: Was im Repo liegt, läuft. Änderungen sind sofort live auf GitHub Pages. Für ein Ein-Personen-Werkzeug gibt es so am wenigsten, was kaputtgehen kann.
**Preis dafür:** Die Datei ist lang. Darum gibt es Tests, die die Funktionen einzeln prüfen.

## 4. Kurzbefehl statt Browser-Erweiterung

**Entscheidung:** Anzeigen werden mit einem iOS-Kurzbefehl gespeichert.
**Warum:** Die Anzeigen werden auf dem iPhone gefunden. Der Kurzbefehl startet direkt aus dem Teilen-Menü von Safari und braucht keine eigene App und keine Erweiterung.
**Folge:** LinkedIn-Anzeigen öffnet die App wieder in Safari und nicht in der LinkedIn-App (Version 1.6.51), weil der Kurzbefehl nur in Safari funktioniert.

## 5. Sofort speichern, Netz zweitrangig

**Entscheidung:** Änderungen erscheinen sofort, gespeichert wird im Hintergrund. Ohne Netz warten sie auf dem Gerät.
**Warum:** Warten nach dem Antippen bricht den Arbeitsfluss, und unterwegs ist das Netz oft schlecht. Lehnt Google eine Änderung ab, wird sie zurückgenommen und es gibt eine Meldung.

## 6. Schneller Start aus dem Gerätespeicher

**Entscheidung:** Antwortet das Netz nicht innerhalb von 0,7 Sekunden, startet die App aus dem Gerät. Eine neuere Version lädt sie im Hintergrund.
**Warum:** Vorher wartete der Start bis zu vier Sekunden. Auch wenn GitHub Pages ausfällt, startet die App.

## 7. Stellenanzeige gegliedert zeigen, Originaltext behalten

**Entscheidung:** Die Anzeige wird nur in der Darstellung sortiert. Der gespeicherte Text bleibt unverändert.
**Warum:** Anzeigen sind unterschiedlich aufgebaut, und eine falsche Gliederung darf nie Text verlieren. Jede Zeile landet in genau einem Abschnitt, und der Originaltext ist einen Tipp entfernt.

## 8. Ansprechperson und Gehalt nur anzeigen, was wörtlich dasteht

**Entscheidung:** Die App sucht beides per festen Mustern im Anzeigentext und in den Notizen. Sie erfindet nichts und holt kein LinkedIn-Profil automatisch.
**Warum:** Ein falscher Name wäre schlimmer als gar keiner. LinkedIn verlangt für Profile eine Anmeldung, deshalb gibt es entweder den Link aus dem Text oder eine LinkedIn-Suche mit Name und Firma.
**Gehalt:** Es erscheint nur „Gehalt“ mit den Zahlen, ohne den Satz drumherum, damit man es auf einen Blick liest.

## 9. ATS-Wert nach festen Regeln statt nach Gefühl

**Entscheidung:** Der Prozentwert kommt aus einer Anforderungsliste und deinem Profil, nach einer festen Rechnung. Siehe [ATS-Bewertung](ATS-Bewertung).
**Warum:** Gleiche Eingabe, gleicher Wert. Das lässt sich nachvollziehen und mit anderen Bewertern vergleichen.

## 10. Ein Zähler für App und Skript

**Entscheidung:** App und Skript teilen eine Versionsnummer. Geändert wird nur der Teil, der sich ändert.
**Warum:** Eine Nummer reicht, um zu sehen, was läuft. Der Changelog sagt bei jeder Version, ob das Skript neu bereitgestellt werden muss.

## 11. Öffentliches Repository ohne private Daten

**Entscheidung:** Im Repo stehen weder Schlüssel noch Tabellen- oder Drive-Kennungen noch Firmen, bei denen man sich beworben hat. Demo und Beispiele nutzen erfundene Firmen.
**Warum:** Das Repo ist öffentlich und soll als Vorlage dienen. Private Werte liegen in einer Datei, die nur auf dem eigenen Rechner existiert.

## 12. KI nur als Hilfe, der Mensch bewirbt

**Entscheidung:** Der Assistent hilft bei Bewertung und Lebenslauf. Abgeschickt wird jede Bewerbung von Hand.
**Warum:** Lebensläufe müssen wahr sein. Darum werden Inhalte nur aus bestätigten Bausteinen gewählt, und Konten, Passwörter und Absenden bleiben beim Menschen.
