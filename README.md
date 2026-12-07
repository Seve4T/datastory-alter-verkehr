
# Opa, gib den Schlüssel ab!

**Was zehn Jahre Schweizer Unfalldaten über Alter und Fahrsicherheit zeigen**

Ein datenjournalistisches Projekt im Rahmen des Moduls Interaktive Medien 3 (IM3) im Studiengang Multimedia Production an der Fachhochschule Graubünden (FHGR), Herbstsemester 2026.

[Zur fertigen Website](https://zu-alt-fuers-steuer-im3.isobopad.myhostpoint.ch/index.html)

## Projektbeschreibung

Ab welchem Alter wird Autofahren zum Sicherheitsrisiko? Für unsere Data-Story haben wir Schweizer Verkehrsunfalldaten und Führerausweisstatistiken der Jahre 2016 bis 2025 ausgewertet. Wir untersuchen die absolute und relative Unfallbeteiligung sowie die Unfallschwere verschiedener Altersgruppen. Die Daten werden mittels eines ETL-Prozesses aufbereitet, in einer Datenbank gespeichert und auf einer interaktiven Scrollytelling-Website visualisiert. Dabei zeigt sich, dass das Alter allein keine eindeutige Altersgrenze begründet.

## Technische Umsetzung

### Backend

Die Datenverarbeitung erfolgt mittels PHP und eines ETL-Prozesses (Extract, Transform, Load).

- **Extract (`etl/extract.php`):** Einlesen der bereitgestellten Unfall- und Führerausweisdaten.
- **Transform (`etl/transform.php`):** Filtern, Bereinigen und Vereinheitlichen der Rohdaten sowie Zusammenführen der Datensätze nach Jahr und Altersgruppe. Berechnung der relativen Unfallbeteiligung pro 100'000 Führerausweisinhaber:innen und des Anteils schwerer oder tödlicher Unfallfolgen.
- **Load (`etl/load.php`):** Speicherung der aufbereiteten Daten in einer SQL-Datenbank.
- **Schema (`etl/schema.sql`):** Definition der Datenbankstruktur.
- **Unload (`unload.php`):** Auslesen der gespeicherten Daten und Bereitstellung im JSON-Format für das Frontend.

### Frontend

Das Frontend wurde mit HTML, CSS und JavaScript umgesetzt. Die aufbereiteten Daten werden mittels `fetch()` dynamisch vom Backend abgerufen und mit Chart.js visualisiert.

Eine scrollgesteuerte Schweizkarte bildet den Einstieg in die Geschichte. Animierte Diagramme vermitteln die statistischen Zusammenhänge schrittweise. Mithilfe eines interaktiven Altersreglers können die Leser:innen ihre eigene Einschätzung abgeben und diese am Ende des Artikels nochmals hinterfragen.

Die gewählte Altersangabe wird mittels Local Storage ausschliesslich lokal im Browser gespeichert. Die Website verfügt über eine responsive Desktop- und Mobile-Ansicht.

## Learnings

### Backend

- Umsetzung eines vollständigen ETL-Prozesses mit PHP.
- Strukturierte Verarbeitung und Bereinigung unterschiedlicher Rohdaten.
- Zusammenführung mehrerer Datenquellen anhand gemeinsamer Merkmale.
- Berechnung statistischer Kennzahlen aus vorhandenen Datensätzen.
- Aufbau und Verwendung einer relationalen SQL-Datenbank.
- Dynamische Bereitstellung von Daten über eine JSON-Schnittstelle.
- Bedeutung eines einheitlichen Datenvertrags zwischen Backend und Frontend.

### Frontend

- Dynamischer Datenabruf mittels `fetch()` und Verarbeitung von JSON-Daten.
- Filterung und Aufbereitung von Datensätzen mit JavaScript.
- Erstellung und individuelle Gestaltung von Diagrammen mit Chart.js.
- Umsetzung scrollgesteuerter Animationen und interaktiver Elemente.
- Speicherung von Nutzereingaben mittels Local Storage.
- Gestaltung einer responsiven Website für Desktop und Mobile.
- Wiederverwendung von Funktionen und gemeinsam geladenen Daten.

### Datenjournalismus und Zusammenarbeit

- Absolute Zahlen können ohne geeignete Bezugsgrösse zu irreführenden Schlussfolgerungen führen.
- Statistische Zusammenhänge müssen journalistisch eingeordnet und methodische Einschränkungen transparent kommuniziert werden.
- Datenvisualisierungen sollen die Geschichte unterstützen und komplexe Zusammenhänge verständlich vermitteln.
- Eine klare Aufgabenverteilung und gemeinsame Schnittstellen erleichtern die Zusammenarbeit zwischen Backend und Frontend.

## Schwierigkeiten

### Datenbeschaffung und Vergleichbarkeit

Eine Herausforderung bestand darin, geeignete und miteinander vergleichbare Datengrundlagen zu beschaffen. Die Unfall- und Führerausweisstatistiken mussten bezüglich Zeitraum, Altersgruppen und Datenstruktur aufeinander abgestimmt werden.

Da die Altersklassen unter 20 Jahren in den beiden Statistiken unterschiedlich definiert sind, haben wir diese aus der vergleichenden Auswertung ausgeschlossen.

### Datenaufbereitung

Die unterschiedlichen Strukturen der Rohdaten erforderten eine sorgfältige Bereinigung und Vereinheitlichung. Die Datensätze mussten korrekt nach Jahr und Altersgruppe zusammengeführt werden, damit die daraus berechneten Kennzahlen aussagekräftig sind.

### Journalistische Einordnung

Eine weitere Schwierigkeit war die Interpretation der Unfallzahlen. Die Anzahl der Führerausweisinhaber:innen ermöglicht zwar einen relativen Vergleich zwischen den Altersgruppen, berücksichtigt jedoch nicht die tatsächlich gefahrenen Kilometer oder die individuelle Fahrhäufigkeit.

Diese Einschränkungen werden innerhalb der Data-Story transparent erläutert.

### Scrollytelling und responsives Design

Die technische Umsetzung der scrollgesteuerten Animationen stellte eine besondere Herausforderung dar. Die Haltepositionen der Diagramme, deren schrittweiser Aufbau sowie die Bedienung mit Maus, Tastatur und Touch mussten aufeinander abgestimmt werden.

Zusätzlich mussten die interaktiven Elemente und Datenvisualisierungen für unterschiedliche Bildschirmgrössen angepasst werden, ohne die Verständlichkeit der Geschichte zu beeinträchtigen.

## Benutzte Ressourcen

### Datenquellen

- [Bundesamt für Statistik (BFS)](https://www.bfs.admin.ch/) – Strassenverkehrsunfälle: ursächliche Beteiligung nach Altersgruppen (2016–2025).
- [Bundesamt für Strassen (ASTRA)](https://www.astra.admin.ch/) – Führerausweisstatistiken (2016–2025).

Die verwendeten Datensätze wurden auf Anfrage per E-Mail in Form von Excel-Dateien zur Verfügung gestellt und im Rahmen des Projekts für die Weiterverarbeitung aufbereitet.

Für die Datenverarbeitung werden die bereitgestellten Datendateien verwendet. Ein direkter Abruf der ursprünglichen Datensätze über eine öffentliche externe API erfolgt nicht.

### Technologien

- HTML – Struktur der Website
- CSS – Gestaltung und responsives Layout
- JavaScript – Interaktivität, Datenabruf und Animationen
- PHP – Serverseitige Datenverarbeitung
- SQL – Speicherung und Abfrage der Daten
- JSON – Datenaustausch zwischen Backend und Frontend
- [Chart.js 4.5.1](https://www.chartjs.org/) – Datenvisualisierung
- [Google Sans Flex](https://fonts.google.com/specimen/Google+Sans+Flex) – Typografie

### Entwicklungswerkzeuge und Hilfsmittel

- [PhpStorm](https://www.jetbrains.com/phpstorm/) – Entwicklungsumgebung
- [GitHub](https://github.com/) – Versionsverwaltung und Zusammenarbeit
- [GitHub Desktop](https://desktop.github.com/) – Verwaltung des gemeinsamen Repositorys
- [Hostpoint](https://www.hostpoint.ch/) – Webhosting und Datenbank
- [ChatGPT](https://chatgpt.com/) – Unterstützung bei technischen Fragen, Codeverständnis und Fehlersuche
- Unterrichtsunterlagen des Moduls Interaktive Medien 3

## Screenshots

### Desktop-Ansicht

![Desktop-Ansicht 1](pictures/desktop1.png) | ![Desktop-Ansicht 2](pictures/desktop2.png)

### Mobile-Ansicht

![Mobile-Ansicht 1](pictures/mobile1.png) | ![Mobile-Ansicht 2](pictures/mobile2.png)

## Marktstand

Am IM3-Marktstand haben wir den vollständigen Datenfluss unseres Projekts anhand einer Bäckerei-Analogie visualisiert und erklärt.

Die Rohstoffe stehen dabei für die ursprünglichen Datensätze, die Bäckerei für deren Transformation, das Lager für die Datenbank und die Verkaufsstelle für die Bereitstellung und Visualisierung der Daten.

Der Datenvertrag übernimmt in dieser Analogie die Funktion eines Rezepts: Er definiert, in welcher Struktur die Daten verarbeitet und weitergegeben werden.

Dadurch konnten wir den technischen Datenfluss von der ursprünglichen Datenquelle bis zur fertigen Data-Story anschaulich vermitteln.

| ![Marktstand 1](pictures/marktstand1.png) | ![Marktstand 2](pictures/marktstand2.png) |

## Projektteam

- Severin Fischer
- Yanik Jann
- Tim Stauffer
- Severin Troesch

## Konfiguration und Sicherheit

Die produktiven Datenbankzugangsdaten werden nicht im öffentlichen GitHub-Repository veröffentlicht. Die Datei `config.php` mit den vertraulichen Zugangsdaten muss von der Versionsverwaltung ausgeschlossen bleiben.
