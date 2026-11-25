# ATS-Bewertung

Der Wert „CV passt (%)“ sagt, wie gut dein Profil zu den Anforderungen einer Anzeige passt. Er ist so gebaut wie die Vorauswahl in Bewerbermanagement-Systemen (englisch ATS).

## Die Rechnung

1. Aus der Anzeige entsteht eine Liste von Anforderungen. Jede hat ein Gewicht: Pflicht zählt 2, Wunsch zählt 1.
2. Jede Anforderung wird gegen dein Profil geprüft:
   - voll erfüllt: 1 Punkt
   - nur verwandt oder nur Grundlagen: 0,5 Punkte
   - fehlt: 0 Punkte
3. Der Wert ist die Summe aus Gewicht mal Punkte, geteilt durch die Summe der Gewichte, in Prozent und gerundet.
4. Die Reisebereitschaft zählt nicht mit. Sie steht aber deutlich in der Anzeige, damit man weiß, worauf man sich einlässt.

## Wer die Liste erstellt

Die Anforderungsliste kann von verschiedenen Bewertern kommen:

1. Claude liest die Anzeige und schreibt die Bewertung samt Begründung („Passt: … Fehlt: …“).
2. Der Kurzbefehl kann Apple Intelligence die Liste erstellen lassen. Das Skript rechnet dann den Wert. In der App steht dort „Apple-KI:“ statt „Claude:“. Bewertungen von Claude werden dabei nie überschrieben.
3. Ein Programm auf dem Mac kann ein lokales Modell (Qwen3 über Ollama) nutzen. Das war ein Versuch, ohne Cloud-Kosten zu bewerten. Er wurde mit Claudes Werten verglichen und ist derzeit pausiert, weil das lokale Modell die Passung im Schnitt zu hoch einschätzte.

## Warum die Rechnung fest ist

Wer die Regeln kennt, kann den Wert prüfen und Bewerter vergleichen. Die Rechnung steht im Skript (`parseSpec_`, `atsScore_`) und hat eine zweite Umsetzung für die Auswertung auf dem Mac, damit beide dasselbe ergeben. Die Tests prüfen ein Beispiel.

## Was der Wert nicht ist

Er ist keine Vorhersage, ob du eingeladen wirst. Er hilft zu entscheiden, wo sich ein angepasster Lebenslauf lohnt. In diesem Projekt war die Schwelle für einen angepassten CV 70 Prozent.
