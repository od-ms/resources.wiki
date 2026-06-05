
## Tools

* Doodle ähnliches Umfragetool vom Land NRW: https://www.terminplaner.nrw/

### Low Code
Fazit: Viele sagen: Anstatttatt Low-Code-Tools zu nutzen, lasst euch das lieber nativ von der KI in einer verbreiteten Sprache (Python..) mit einem guten Framework programmieren.

Empfehlungsliste
* N8N - Sehr gutes Tool, aber man muss beachten ob man nicht evtl. die Enterprise-Lizenz benötigt, dann wird es teuer.
* ReTool, Lowcoder, Appsmith 
* Budibase
* NEGZ Arbeitskreis Low Code
* formcycle & Transconnect (Wird in Sachsen genutzt)
* Seatable (On Premise: Kostenlos für 3 Nutzer, Cloud: Kostenlos bis zu 25 Nutzer)

## Warum ist Excel nicht zur Datenspeicherung geeignet?

* Kein Zugriffsmanagement, mangelnde Zugriffssicherheit
* Fehlende Nachverfolgbarkeit von Änderungen
* Keine zentrale Datenhaltung
* Fehleranfällig, Gefahr von ungewollten Änderungen
* Keine Datenvalidierung
* Systemsicherheit gefährdet durch Excel-Macros

## Warum gibt es denn so viele verschiedene Fachanwendungen in der Stadtverwaltung?

Zitat: "Auch in kleinen Kommunen kommen da schonmal **700 verschiedene Fachandwendungen** zusammen." - Wurde in einem KDN Paneltalk gesagt.

**Mal ein paar Beispiele:** VHS Kursverwaltung, Kassenautomatensoftware Bücherei, Sportamt Sportstättenbelegungsplanung, Büroverwaltung für Vermessungs- und Katasterwesen, Software für Einschreiben, Verwaltungssoftware Pflanzen und Tierschutz, Trinkwasserdatenerfassungs- und Informationssystem, Fahrtenschreiberauswertung, Förstersoftware, Theatersoftware, Museumssoftware, Software für Geschwindigkeitsüberschreitungen, Planung Schülerbeförderung..

^ Das ist nur ein zufällig ausgewählter Ausschnitt. In jedem Fachbereich gibt es spezielle Anwendungen, teils in zweistelliger Anzahl. 

# Tabellen sind nicht gleich Tabellen

## Tabellen im Wide-Format

Die Jahre sind dabei als Spalten modelliert:

Kennzahl | 2022 | 2023 | 2024
-- | -- | -- | --
Umsatz | 100 | 120 | 130
Kosten | 80 | 90 | 95

Das nennt man auch:
* Wide Format (breites Format)
* Pivotierte Tabelle
* Kreuztabelle (Cross Tab)
* In Datenanalyse-Tools auch oft einfach Pivot-Format

Wann das Wide Format sinnvoll sein kann? Wenn..
* Menschen die CSV direkt in Excel ansehen.
* Die Anzahl der Jahre feststeht.
* Berichte und Auswertungen primär tabellarisch dargestellt werden.
* Das empfangende System intern genau dieses Layout erwartet.
Für reine Maschinenkommunikation ist das Wide Format dagegen oft unnötig starr.

## Tabellen im Long-Format

Jahr | Bezeichnung | Wert
-- | -- | --
2022 | UMSATZ | 100
2023 | UMSATZ | 120
2024 | UMSATZ | 130
2022 | KOSTEN | 80
2023 | KOSTEN | 90
2024 | KOSTEN | 95

Das nennt man auch:
* Long Format (langes Format)
* Normalisierte Struktur
* Tidy Data (nach dem Konzept von Hadley Wickham)
* EAV-Modell (Entity-Attribute-Value), wobei das etwas allgemeiner ist

Warum sollte man das tun? 
* Für einen automatisierten Datenaustausch würde ich fast immer das <strong>Long Format</strong> bevorzugen:</p>
<pre><code class="language-csv">jahr;kennzahl;wert
2022;UMSATZ;100
2023;UMSATZ;120
2024;UMSATZ;130
2022;KOSTEN;80
2023;KOSTEN;90
2024;KOSTEN;95
</code></pre>

Vorteile:
* Neue Jahre erfordern keine Änderung der Struktur.
* Neue Kennzahlen erfordern keine Änderung der Struktur.
* Einfach in Datenbanken importierbar.
* Einfach mit Python, SQL, Pandas, Spark usw. verarbeitbar.
* Keine dynamischen Spaltennamen.
* Schema bleibt über Jahre stabil.

Beispielsweise genügt in Python:
<pre><code class="language-python">df = pd.read_csv("daten.csv", sep=";")

umsatz = df[df["kennzahl"] == "UMSATZ"]
</code></pre>

Für den Datenaustausch würde ich ein Long Format mit den Spalten <code>jahr</code>, <code>kennzahl</code>, <code>wert</code> bevorzugen. Dadurch bleibt das Schema unabhängig von der Anzahl der Jahre und Kennzahlen stabil. Falls für die Darstellung ein Wide Format benötigt wird, kann dieses im Verarbeitungsschritt jederzeit per Pivotierung erzeugt werden. Das ist im Data-Engineering-Umfeld heutzutage meist die robustere und wartungsärmere Lösung.

