# 09 – Experimentierplan und Forschungslog

## 1. Forschungsphasen

| Phase | Aufgabe | Ergebnis/Abnahme |
|---|---|---|
| P0 – Formalisierung | Geometrie, Invarianten, Symbolik und Datenvertrag | überprüfbare Gleichungen, definierte Grenzfälle (diese Arbeitsfassung) |
| P1 – synthetischer Generator | bekannte lineare und nichtlineare Hüllen mit kontrollierten Pfaden und Rauschen | Detektor erkennt ideale Fälle, lehnt Gegenbeispiele ab; Test auf Zukunftsunabhängigkeit |
| P2 – Datensatz und Scanner | beschlossene BTC-Datenquelle, Chronologie, Fenster- und Qualitätslog | reproduzierbarer Ereigniskatalog einschließlich abgewiesener Kandidaten |
| P3 – Umgebungsatlas | normierte Vor-/Innen-/Nachgeschichte, Klassen, Kontrollfenster | Tabellen/Verteilungen, zufällige visuelle Stichproben, keine behauptete Live-Prognose |
| P4 – Bestätigungsstudie | festgelegte Hypothesen und zeitlich validierte Modelle | Wahrscheinlichkeitsgüte, Unsicherheitsintervalle, Nullvergleiche |
| P5 – Mikrostruktur | Trades, Quotes, Tiefe, gekoppelte Märkte | Zusatznutzen gegenüber Geometrie getrennt nach Datenstufe |
| P6 – ökonomische Simulation | Ausführungsmodell, Kosten, Risikometriken | Ergebnis nach Kosten und robusten Kontrollen; keine realen Orders |
| P7 – Replikation | weitere Perioden, Auflösungen und Instrumente; prospektiver Shadow-Test | dokumentierte Stabilität oder Widerlegung |

P0 ist dokumentiert, aber noch nicht empirisch validiert. P1 bis P7 sind offen.

## 2. Konkrete erste Experimente

| ID | Fragestellung | Vorgehen | Erfolgskriterium |
|---|---|---|---|
| E001 | Koordinatenwechsel korrekt? | analytische Beispiele und synthetische Grenzwerte; affine Transformationen und Spiegelung | numerisch konsistent innerhalb deklarierter Toleranz; degenerierte Fälle klar abgelehnt |
| E002 | Erkennt der Scanner echte Konvergenz? | ideale bekannte Hüllen mit unterschiedlichem Formparameter, Amplitude, Phase und Tickraster; Parallel-/Expansions-/Trendkontrollen | erwartete Parameter und Klassen; Fehlerfälle dokumentiert |
| E003 | Wie oft entsteht ein scheinbares Dreieck zufällig? | fixe Nullsimulationen über vielfältige Rauschintensitäten und Volatilitätsregime | Trefferhäufigkeit samt Unsicherheit; Schwellen nicht nach späteren Testresultaten wählen |
| E004 | Ist die Erkennung kausal? | wiederholter Replay mit abgeschnittener und veränderter Zukunft; zwei Durchläufe mit identischem Prefix | identische Kandidaten, Parameter, IDs und Featurewerte bis zum Schnitt |
| E005 | Sind die Hüllen wirklich linear? | lineare, parallele, exponentielle und flexible Hüllen im gleichen Fenster vergleichen (gemeinsame Gütefunktion, Komplexitätskontrolle, ggf. zeitlich gehaltene Teilfenster) | Gütevergleich und systematische Residuen, kein vorausgesetztes Sieger-Modell |
| E006 | Wie sehen Vorgeschichten von Kompression aus? | Ereigniskatalog vs. passende verfügbare Kontrollzeitpunkte; Merkmalsverteilungen aus definierten Rückblickfenstern | Effektgrößen und Cluster-Unsicherheit, Vergleichbarkeit dokumentiert |
| E007 | Hat die Form Richtungs- oder Bewegungsinformation? | vorregistrierte Hypothesen H2–H5, B-Label, zeitliche Splits | Verbesserung der primären Vorhersagemetrik relativ zur Baseline oder dokumentierter Nullbefund |
| E008 | Trägt die Widerstandslandkarte zusätzliche Information? | auf identischem Ereignissatz mit vorhandenen L2/Trade-Daten Geometrie gegen Geometrie+Mikrostruktur testen | gepaarter unabhängiger Vergleich, Datenlücken und Abdeckung offengelegt |
| E009 | Ist ein Befund übertragbar? | fixierte Spezifikation auf weitere Auflösungen, Zeitblöcke und Märkte anwenden | stabiler Effekt oder klare Einschränkung der Gültigkeitsdomäne |
| E010 | Überlebt möglicher Nutzen Kosten und Latenz? | erst nach prognostischem Nachweis: ökonomische Simulatorvarianten | G4 nach [Validierungsregeln](08_OEKONOMISCHE_VALIDIERUNG.md), andernfalls keine positive ökonomische Schlussfolgerung |

## 3. Synthetischer Generator als erste Implementierung

Für lineare Hüllen wähle $`A_{0}>0`$, $`k>0`$, beliebiges $`m`$, Anfangsmittel $`M_{0}`$ und Zeitraster bis deutlich vor $`T_{*}`$. Erzeuge

```math
p_{i}=M_{0}+mt_{i}+(A_{0}-kt_{i})z_{i}
```

mit folgenden Varianten für $`z_{i}`$: deterministisch alternierende Randkontakte, Sinus (mit bekanntem Frequenzparameter), zufällige bounded Pfade, kurze Überschreitungen, monotone Pfade, nur mittige Fluktuation. Preisquantisierung und OHLC-Aggregation (aus dichterer synthetischer Tickfolge) explizit dokumentieren. Ergänze unterschiedliche Scheinstrukturen aus nicht beschränktem Rauschen und nichtstationärer Volatilität. Seeds, Parameter und Erwartungsklassen in versionierter Testtabelle ablegen.

Zukunftslabels bei synthetischen Szenarien können kontrolliert erzeugt werden. Der Detektor darf diese labels nicht sehen. Insbesondere identische Vergangenheit mit verschiedenen nachfolgenden Bewegungen zeigt, weshalb die Geometrie allein die Richtung nicht deterministisch festlegt.

## 4. Ergebnisprotokoll (Vorlage)

Kopiere diese Liste pro Experiment in ein neu versioniertes Ergebnisdokument:

- Experiment-ID, Datum, Autor/Implementierungsversion, Status (geplant/explorativ/konfirmatorisch/fehlgeschlagen).
- Hypothese und Nullmodell, primäre Zielgröße, minimale relevante Effektgröße, Auswertungsverfahren.
- Markt, Datenstufe und Datensatz-Hash; Zeitintervall, Splits, Puffer, Datenqualitätsbericht.
- Detektor-, Feature-, Label- und Modellversion, alle Parameter und Seeds; Anzahl getesteter Varianten.
- Stichprobe: gescannte Fenster, Treffer, eindeutige Ereignisse, Kontrollen, ausgeschlossene Fälle/Ablehnungsgründe, fehlende/mehrdeutige Outcomes und zeitliche Cluster.
- Baseline und experimentelles Modell, Ergebnisse mit Unsicherheit, Kalibrierung, disaggregierte Befunde.
- Bei ökonomischem Experiment: Ausführungsannahmen/Kosten, Netto- und Risikometriken.
- Verifikation, Abweichungen vom vorregistrierten Plan, Interpretationsgrenzen, Ergebnisentscheidung, Anschlussfrage.

Ergebnisse müssen auf die genaue Geometrie- und Konfigurationsversion zurückführbar sein. Eine Änderung nach Betrachtung der Testlabels ist explorativ und braucht neue unabhängige Bestätigung.

## 5. Offene Forschungsanschlüsse

1. Welche zulässige Zeitauflösung maximiert die Informationsdichte ohne Mikrostrukturrauschen zu ignorieren?
2. Welche Eigenschaft der Vorgeschichte führt zur Bildung eines Dreiecks statt eines parallelen Korridors?
3. Wie unterscheidet sich die geometrische Spitze von der empirischen First-Passage-Verteilung?
4. Ist die relative Rate $`\Gamma`$ nach Kontrolle der aktuellen Breite überhaupt ein zusätzlicher Prädiktor?
5. Ist die innere Preisbewegung eher zufällig, oszillatorisch oder zustandsabhängig?
6. Besteht eine reale Auf-/Abwärtsasymmetrie bei gespiegelt vergleichbaren Korridoren?
7. Sind Formmerkmale von Preisniveau, Beobachtungsfenster und Marktregime wirklich transportierbar?
8. Ab wann verschwindet ein statistischer Effekt unter Kosten und mangelnder Ausführbarkeit?

## 6. Nächster konkreter Schritt

Keine Handelslogik. Zuerst eine kleine, reine Geometriebibliothek und synthetische Testfälle implementieren; danach Reader/Replays und Scanner auf echtem historischen Material. Sprache und Architektur sind hier bewusst nicht zwingend festgelegt. Eine Java-Implementierung wäre eine mögliche Anschlussaufgabe, nicht Bestandteil dieser Dokumentation.

## Forschungslog

- 2026-12-23: Version 0.1 – Definition der Dreieckskompression, zwei Randgeraden und ihre Mittelpunkt-Breiten-Transformation, normierte Zustandsbewegung, Widerstandslandkarte, kausales Detektionsverfahren, getrennte Ausbruchsbegriffe, Datenvertrag und empirischer Prüfplan. Sämtliche Markthypothesen sind offen; keine realen Daten ausgewertet und keine Handelsleistung gemessen.
