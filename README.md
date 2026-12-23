# FISI-Trainer

**Offline-Lern-App für Android zur IHK-Abschlussprüfung Fachinformatik Systemintegration, entwickelt mit Claude Code.**



https://github.com/user-attachments/assets/22ecec28-b5b9-4699-84dd-86684bc45bf9



<p>
<img src="screenshots/LernApp_01_Startseite.png" width="240" alt="Startseite">
<img src="screenshots/LernApp_02_Suche.png" width="240" alt="Suche über alle Themen">
</p>

## Auf einen Blick

- Prüfungsnah üben mit sofortigem Feedback, automatischer Auswertung und Note
- Lernen in Zusammenhängen: Jeder Fachbegriff öffnet per Tipp eine Kurzerklärung
- Wiederholung nach dem Leitner-System und Prognose-Klausuren aus eigener Prüfungsanalyse

## Idee

In der Vorbereitung auf die IHK-Abschlussprüfung als Fachinformatikerin für Systemintegration war der Lernstoff auf Fachbücher, alte Prüfungen und eigene Mitschriften verteilt. Gedruckte Prüfungsbücher mit separatem Lösungsheft eignen sich kaum zum Lernen unterwegs, fertige Karteikarten waren mir zu ausführlich, und beim Üben fehlte direktes Feedback.

Ziel war eine App, die drei Prinzipien guter Lehre umsetzt: sofortiges Feedback, regelmäßige Wiederholung und Lernen in Zusammenhängen statt Auswendiglernen. Offline auf dem Handy, damit sie immer dabei ist.

## Aufbau

### Startseite und Suche

Suchleiste und drei Bereiche: basis, prognose und smash or pass?. Die Suche ist fehlertolerant und führt direkt zu Fachbegriffen oder Prüfungsaufgaben.

### „basis“: prüfungsnah üben

Prüfungsaufgaben früherer Jahrgänge mit allen drei Prüfungsteilen, dazu ein gemischter Modus. Zu jeder Aufgabe gibt es Aufgabenstellung, Eingabefeld, automatische Auswertung und Musterlösung. Am Ende berechnet die App Punkte und Note nach dem IHK-Notenschlüssel.

Ausgewertet werden neun Aufgabentypen, von Freitext und Rechenaufgaben bis zu grafischen Aufgaben wie Netzplänen.

<img src="screenshots/LernApp_03_Basis_Klausurauswahl.png" width="240" alt="Auswahl der Jahrgänge">

### Lernen in Zusammenhängen

Der Kern der App. Ein Info-Button neben jeder Aufgabe erklärt den fachlichen Hintergrund, ohne die Lösung zu verraten. Fachbegriffe sind gepunktet unterstrichen und öffnen per Tipp eine Kurzerklärung.

Wichtige Themen haben eine eigene Begriffsseite mit Querverweisen und passenden Prüfungsaufgaben.

<p>
<img src="screenshots/LernApp_06_Infobutton_Themenerklaerung.png" width="190" alt="Info-Button">
<img src="screenshots/LernApp_07_Kurzerklaerung_Fachbegriff.png" width="190" alt="Kurzerklärung">
<img src="screenshots/LernApp_08_Begriff_Zusammenhang.png" width="190" alt="Zusammenhang">
<img src="screenshots/LernApp_09_Begriffsseite_Pruefungsbezug.png" width="190" alt="Begriffsseite">
</p>

### „prognose“: Schwerpunkte setzen

Grundlage ist meine Auswertung, welche Themen in den vergangenen Prüfungen wie oft und in welcher Kombination vorkamen. Daraus hat Claude fünf Prognose-Klausuren erstellt.

Jede Aufgabe enthält eine begründete Einschätzung, wie wahrscheinlich das Thema drankommt, mit Verweis auf frühere Jahrgänge. So lässt sich die Lernzeit gezielt auf die wichtigsten Themen legen.

<img src="screenshots/LernApp_10_Prognose_Wahrscheinlichkeit.png" width="240" alt="Prognose-Klausur">

### „smash or pass?“: Wiederholen mit System

Karteikarten je Prüfungsteil mit Wischgeste zur Selbsteinschätzung. Ein Tipp zeigt die Erklärung, nicht gewusste Karten kommen am Ende erneut. Langfristig wiederholt die App nach dem Leitner-System mit Abständen von 1, 3, 7 und 21 Tagen.

## Technik

| | |
|---|---|
| Plattform | Web-App mit HTML, CSS und JavaScript ohne Framework, als Android-App verpackt, vollständig offline |
| Architektur | Logik (Bewertung, Wiederholung, Rechengeneratoren) und Oberfläche getrennt, feste Werte zentral an einer Stelle |
| Daten | Inhalte als JSON-Dateien mit dokumentiertem Format, automatische Prüfung durch einen Validator |
| Dokumentation | Architekturentscheidungen als ADRs (Architecture Decision Records), zum Beispiel zur Suchlogik |
| Werkzeuge | Visual Studio Code mit Claude Code |

## Vorgehen

Den Code habe ich mit Claude Code umgesetzt. Meine Rolle: Anforderungen und didaktisches Konzept vorgeben, auf dem Handy testen und schrittweise verbessern. Mit wachsendem Umfang habe ich ein festes Datenformat und einen automatischen Validator eingeführt, damit die Inhalte konsistent bleiben.

## Datenschutz und Urheberrecht

- **Datenschutz:** keine Anmeldung, keine Internetverbindung, Lernstand nur lokal auf dem Gerät.
- **Urheberrecht:** Wegen der enthaltenen Original-Prüfungsaufgaben nutze ich die App ausschließlich privat und gebe sie nicht weiter. Deshalb enthält dieses Repository weder die App noch den Code.

## Erkenntnisse

- Das Ergebnis KI-gestützter Entwicklung hängt vor allem von klaren Anforderungen und gründlichem Testen ab.
- Sofortiges Feedback und Wiederholung in festen Abständen sorgen dafür, dass Wissen bleibt.
- Vernetzte Erklärungen helfen, auch unbekannte Aufgaben sicher zu lösen.
- Kurze Hilfen direkt im Text senken die Hürde bei Fachbegriffen.
