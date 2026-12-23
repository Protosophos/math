# Dreieckskompression – geometrische und stochastische Marktstruktur

*Forschungsprogramm · Version 0.1 · 2026-12-23 · Status: theoretisches Fundament, noch ohne empirisches Ergebnis*

## Leitidee

Ein Marktpreis wird nicht als isolierte Zahl untersucht, sondern als Bewegung in einem zeitabhängigen Korridor. Dessen obere und untere Begrenzung können sich nähern, parallel verlaufen oder auseinanderlaufen. Für die erste Forschungsphase interessieren ausschließlich **konvergierende, linear begrenzte Korridore mit positiver Breite**, im Folgenden Kompressionsdreiecke. Parallelität und Expansion bleiben Vergleichs- und Kontrollfälle.

Die Untersuchung beginnt mit Geometrie, nicht mit einem Kauf- oder Verkaufssignal. Erst wenn die Formation reproduzierbar erkannt, ihr Umfeld vermessen und ihre Auflösung unabhängig ausgewertet werden kann, lässt sich nach einer statistisch belastbaren Prognosekraft fragen.

## Forschungsfragen

1. Welche minimalen Parameter beschreiben Form, Richtung und Intensität einer Kompression?
2. Welche Größen bleiben bei Preis-, Zeit- und Maßstabsänderungen erhalten?
3. Lassen sich Dreiecke automatisch und ohne Kenntnis der Zukunft entdecken?
4. Welche Vorgeschichten, inneren Bewegungsmuster und Liquiditätszustände führen wiederholt zu ihnen?
5. Haben solche Zustände eine zusätzliche Information über Richtung, Zeitpunkt oder Größe späterer Ausbrüche?
6. Überlebt ein Befund zeitlich unabhängige Tests, Marktwechsel und realistische Transaktionskosten?

## Dokumente

| Dokument | Inhalt |
|---|---|
| [01_GEOMETRIE.md](01_GEOMETRIE.md) | Definitionen, Mittellinie, Breite, Schnittpunkt, Klassifikation und Normalform |
| [02_PARAMETER_UND_INVARIANTEN.md](02_PARAMETER_UND_INVARIANTEN.md) | Koordinatenwechsel, Einheiten, Skalierung, Symmetrie, Messkatalog |
| [03_DYNAMIK_UND_SIGNALE.md](03_DYNAMIK_UND_SIGNALE.md) | Kugelmodell, Widerstandslandkarte, Druck, Spannung, Laplace-Analogie, Signalverarbeitung |
| [04_DATENMODELL.md](04_DATENMODELL.md) | Datenquellenklassen, Zeitachsen, Messobjekte, Qualität und Reproduzierbarkeit |
| [05_ERKENNUNG.md](05_ERKENNUNG.md) | Kausaler Detektor, Bewertung, Mehrskaligkeit, synthetische Tests |
| [06_EREIGNISSE_UND_UMGEBUNG.md](06_EREIGNISSE_UND_UMGEBUNG.md) | Vorgeschichte, Kompression, Auflösung, Vergleichsgruppen und Ergebnisdefinition |
| [07_STATISTIK_UND_HYPOTHESEN.md](07_STATISTIK_UND_HYPOTHESEN.md) | Hypothesen, bedingte Wahrscheinlichkeiten, Nullmodelle, zeitliche Validierung |
| [08_OEKONOMISCHE_VALIDIERUNG.md](08_OEKONOMISCHE_VALIDIERUNG.md) | Kosten, Ausführbarkeit, Risiko, Grenzen eines möglichen Handelsvorteils |
| [09_EXPERIMENTE_UND_ROADMAP.md](09_EXPERIMENTE_UND_ROADMAP.md) | erste Experimente, Abnahmekriterien, offene Fragen |
| [10_REFERENZEN.md](10_REFERENZEN.md) | wissenschaftliche Anschlüsse und Abgrenzung |

Grundlagen im Repository: [Analysis, Reihen und Integraltransformationen](../ANALYSIS.md), [Operatoren](../OPERATORS.md), [Symmetrien und Gruppen](../SYMMETRY_GROUPS.md).

## Erkenntnisstatus

- **Definition:** im Modell festgelegter Begriff.
- **Identität/Satz:** aus angegebenen Voraussetzungen hergeleitete mathematische Eigenschaft.
- **Messvorschrift:** operationalisierte, versionierbare Regel; zunächst nicht zwingend optimal.
- **Arbeitsbild:** heuristische Analogie (insbesondere Mechanik).
- **Hypothese:** widerlegbare Aussage über Daten.
- **Ergebnis:** erst nach dokumentiertem Experiment mit Unsicherheitsangabe.

Diese Unterscheidung ist verbindlich. Ein Dreieck allein ist kein Nachweis gespeicherter Energie, kausaler Steuerung oder zukünftiger Preisrichtung. Die Bezeichnung „Wissenschaft“ meint hier ein offenes, falsifizierbares Forschungsprogramm, nicht eine bereits etablierte eigenständige Disziplin.

## Ablauf

Rohdaten → Messung/Qualitätskontrolle → kausale Erkennung → fixierte Ereignisse → Umgebungsmerkmale → spätere Ergebnislabels → statistische Auswertung → ökonomischer Simulationstest → unabhängige Replikation.

Jede Stufe hat eigene Eingaben, Ausgaben und Versionsnummern. Geometrie darf auch ohne Orderbuchdaten untersucht werden. Ein Chart allein lässt jedoch keine direkte Aussage über aggressive Orders oder wartende Liquidität zu.

**Erfolgskriterium:** belastbare zusätzliche Information gegenüber geeigneten Nullmodellen; möglicher ökonomischer Nutzen ist eine separate, strengere Prüfung. Kein Profitversprechen und keine Empfehlung zu realen oder gehebelten Positionen. Nullresultate gehören ausdrücklich zum Forschungsstand.

Das Repository ist öffentlich. Keine Kontodaten, privaten Trades, API-Schlüssel oder personenbezogenen Daten ablegen.
