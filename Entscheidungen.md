# Entscheidungen

Zu jeder Entscheidung steht, was gewählt wurde, was dagegen sprach und warum es trotzdem so ist.

## 1. Google-Tabelle als Datenbank

**Entscheidung:** Alle Daten liegen in einer Google-Tabelle im eigenen Konto.
**Warum:** Sie ist kostenlos, und die Daten bleiben auch ohne die App leicht überschaubar und nutzbar. Datenschutz: Die Daten liegen direkt bei mir und nirgendwo anders.
**Preis dafür:** Die Tabelle ist langsamer als eine echte Datenbank. Darum speichert die App im Hintergrund und zeigt Änderungen sofort an (Entscheidung 5).

## 2. Apps Script als Backend

**Entscheidung:** Ein Google Apps Script auf der Tabelle nimmt alle Aufrufe an.
**Warum:** Es läuft kostenlos im selben Konto wie die Tabelle, braucht keinen Server und nutzt Gmail und Drive ohne weitere Anmeldung. Datenschutz: Auch hier bleiben die Daten bei mir.
**Preis dafür:** Eine neue Skript-Version muss von Hand bereitgestellt werden. Darum steht in jedem Changelog-Eintrag, ob das nötig ist.

## 3. Eine einzige HTML-Datei, kein Build

**Entscheidung:** Die ganze App ist eine Datei mit Vanilla-JavaScript.
**Warum:** Bewusst für Einfachheit gewählt und beibehalten, weil es funktioniert. Kein Build-Schritt heißt: Was im Repo liegt, läuft. Änderungen sind sofort live auf GitHub Pages, und es gibt wenig, was kaputtgehen kann.
**Preis dafür:** Die Datei ist lang. Darum gibt es Tests, die die Funktionen einzeln prüfen.

## 4. Kurzbefehl statt Browser-Erweiterung

**Entscheidung:** Anzeigen werden mit einem iOS-Kurzbefehl gespeichert.
**Warum:** Ich suche überwiegend am Handy. Der Kurzbefehl startet direkt aus dem Teilen-Menü von Safari und braucht keine eigene App und keine Erweiterung.
**Folge:** LinkedIn-Anzeigen öffnet die App wieder in Safari und nicht in der LinkedIn-App (Version 1.6.51), weil der Kurzbefehl nur in Safari funktioniert.

## 5. Sofort speichern, Netz zweitrangig

**Entscheidung:** Änderungen erscheinen sofort, gespeichert wird im Hintergrund. Ohne Netz warten sie auf dem Gerät.
**Warum:** Warten nach dem Antippen bricht den Arbeitsfluss, und unterwegs ist das Netz oft schlecht. Lehnt Google eine Änderung ab, wird sie zurückgenommen und es gibt eine Meldung.

## 6. Schneller Start aus dem Gerätespeicher

**Entscheidung:** Antwortet das Netz nicht innerhalb von 0,7 Sekunden, startet die App aus dem Gerät. Eine neuere Version lädt sie im Hintergrund.
**Warum:** Ich öffne die App oft nur kurz zwischendurch, und vorher wartete der Start bis zu vier Sekunden. Langes Warten auf eine App wirkt unprofessionell. Auch wenn GitHub Pages ausfällt, startet die App.

## 7. Stellenanzeige gegliedert zeigen, Originaltext behalten

**Entscheidung:** Die Anzeige wird nur in der Darstellung sortiert. Der gespeicherte Text bleibt unverändert.
**Warum:** Die Gliederung soll helfen, verschiedene Stellenanzeigen leichter miteinander zu vergleichen. Manche Anzeigen nennen ihre Abschnitte anders, dann sitzt die Gliederung nicht. Deshalb ist der Originaltext immer einen Tipp entfernt. Nach meiner Einschätzung erkennt die App etwa 98 % der Anzeigen richtig, perfekt ist es noch nicht. Jede Zeile landet in genau einem Abschnitt, es geht kein Text verloren.

## 8. Ansprechperson und Gehalt nur anzeigen, was wörtlich dasteht

**Entscheidung:** Die App sucht beides per festen Mustern im Anzeigentext und in den Notizen. Sie erfindet nichts und holt kein LinkedIn-Profil automatisch.
**Warum:** Mein Grundsatz ist: lieber nichts als etwas Falsches. Ein falscher Name wäre schlimmer als gar keiner. LinkedIn verlangt für Profile eine Anmeldung, deshalb gibt es entweder den Link aus dem Text oder eine LinkedIn-Suche mit Name und Firma.
**Gehalt:** Es erscheint nur „Gehalt“ mit den Zahlen, ohne den Satz drumherum, damit man es auf einen Blick liest.

## 9. ATS-Wert nach festen Regeln statt nach Gefühl

**Entscheidung:** Der Prozentwert kommt aus einer Anforderungsliste und deinem Profil, nach einer festen Rechnung. Siehe [ATS-Bewertung](ATS-Bewertung).
**Warum:** Solche Bewertungen sind im HR-Bereich weit verbreitet. Ich will auf einen Blick sehen, wie gut eine Stelle passt, bevor ich Details lese. Und ich wollte ein Online-Sprachmodell mit einer lokalen Variante vergleichen: Würde man so eine App auf den Markt bringen, ließe sich dann auch lokal bewerten, ohne von einem bezahlten Modell abzuhängen oder viele Tokens zu verbrauchen? Mit festen Regeln gilt: Gleiche Eingabe, gleicher Wert.

## 10. Ein Zähler für App und Skript

**Entscheidung:** App und Skript teilen eine Versionsnummer. Geändert wird nur der Teil, der sich ändert.
**Warum:** So behalte ich Änderungen im Überblick und kann später nachvollziehen, wie das System Schritt für Schritt entstanden ist. Daraus will ich lernen, was ich früher hätte festlegen müssen (siehe [Lessons learned](Lessons-learned)). Der Changelog sagt außerdem bei jeder Version, ob das Skript neu bereitgestellt werden muss.

## 11. Öffentliches Repository ohne private Daten

**Entscheidung:** Im Repo stehen weder Schlüssel noch Tabellen- oder Drive-Kennungen noch Firmen, bei denen man sich beworben hat. Demo und Beispiele nutzen erfundene Firmen.
**Warum:** Andere sollen sehen, woran ich arbeite und wie ich an Dinge herangehe. Persönliche Daten, etwa welche Stellen mich interessieren, wollte ich nie teilen. Wer die App selbst nutzt, soll seine Daten ebenfalls geschützt wissen: Weder ich noch jemand anderes hat Zugriff darauf. Auch der Schlüssel dient dem Datenschutz. Private Werte liegen in einer Datei, die nur auf dem eigenen Rechner existiert. In Version 1.6.36 wurden auch Firmennamen aus dem Changelog entfernt.

## 12. KI nur als Hilfe, der Mensch bewirbt

**Entscheidung:** Der Assistent hilft bei Bewertung und Lebenslauf. Abgeschickt wird jede Bewerbung von Hand.
**Warum:** Nicht jeder Baustein eines Lebenslaufs ist für jede Stelle wichtig, darum hilft die KI beim Auswählen. Sie ersetzt den Menschen aber nicht: Jeder Lebenslauf wird einzeln geprüft, damit keine Fehler entstehen. Nichts Falsches, keine Unwahrheiten. Inhalte kommen nur aus bestätigten Bausteinen, und Konten, Passwörter und Absenden bleiben beim Menschen. Beim Bau hat Claude (Anthropic) als Assistent geholfen. Konzept, Anforderungen und Tests mit echten Bewerbungen sind von mir.
