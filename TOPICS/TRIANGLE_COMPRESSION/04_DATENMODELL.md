# 04 – Datenmodell und Messvertrag

## 1. Untersuchungsgegenstand

Erster empirischer Gegenstand: BTC an einem eindeutig bezeichneten Spot- oder Perpetual-Markt; keine Vermischung von Märkten. Die Auswahl der konkreten Börse und des Datensatzes erfolgt vor dem Pilotversuch nach Datenqualität und Verfügbarkeit. Markt, Paar, Kontrakttyp, Quotewährung und Mengenmaß sind Pflichtangaben.

| Datenstufe | Beobachtung | mögliche Aussagen |
|---|---|---|
| A: OHLCV | abgeschlossene Kerzen, Handelsvolumen | lineare Hüllen, Trend, Volatilität, Vor-/Nachgeschichte |
| B: Trades und L1 | Ausführungen, beste Bid/Ask und Mengen | Midquote, Spread, aggressiver Flow bei vorhandenen Flags |
| C: L2/L3 | Snapshots, Deltas und ggf. Orderereignisse | sichtbare Tiefe, Bestandsdynamik, bei geeigneten Feeds Ausführungen/Stornierungen |
| D: mehrere Märkte | separat aufgebaute Zeitreihen | Preisabstand, verzögerte Zusammenhänge |

Stufe A ist ein sinnvoller Start für einen langen geometrischen Katalog. Sie darf nicht benutzt werden, um eine tatsächliche Widerstandslandkarte oder Aggressionsrichtung vorzutäuschen. Kerzenvolumen ist nicht gleich Kaufdruck. Perpetual-Kontrakte können ein anderes Mengenmaß als BTC haben; Kontraktmultiplikator und lineare/inverse Abrechnung eindeutig erfassen.

## 2. Zeit, Preis und Herkunft

- Zeit intern UTC/Epoch mit dokumentierter Auflösung; Kerzenintervall links geschlossen, rechts offen.
- Mindestens Exchange-Zeit und – falls vorhanden – Empfangs-/Verarbeitungszeit getrennt speichern. Für Online-Simulation ist die tatsächliche Informationsverfügbarkeit maßgeblich; ohne Empfangszeit konservative, deklarierte Latenzmodellierung.
- Nur abgeschlossene Kerzen für die OHLCV-Erkennung verwenden. Kein High/Low der noch laufenden Kerze, außer ausdrücklich anders definierter Tickdetektor.
- Kein Future-Forward-Fill. Letzte gültige Quote höchstens bis zu einem konfigurierten Alterslimit halten; sonst fehlend.
- Preise, Mengen und Gebühren in originaler Genauigkeit speichern. Für Hüllenschätzungen Gleitkomma nach expliziter Normalisierung möglich.
- Chronologische Aggregation mit deterministischem Tie-Breaker (Börsensequenz vor Feed-Empfangsreihenfolge, soweit verfügbar). Fehlende Intervalle als Lücken markieren, nicht unbesehen Handelsstillstand oder Nullvolumen annehmen.
- Rohdaten unverändert, abgeleitete Daten versioniert; Datenrevisionen als neue Version führen.

## 3. Logische Objekte (sprachunabhängiger Vertrag)

Die Feldnamen sind Vorschläge für spätere Implementierung; sie sind keine konkrete Programmierschnittstelle.

| Objekt | Pflichtinhalt |
|---|---|
| MarketId | venue, instrument, marketType, currency, quantityUnit, tickRule, contractSpecVersion |
| RawDataset | source, marketId, range, granularity, fileHashes, acquiredAt, schemaVersion, gapReport |
| Observation | eventTime, availableAt, sequence, marketId, priceKind, qualityFlags |
| Bar | start, end, open, high, low, close, volume, count (falls verfügbar), complete |
| BookState | sequence, bidLevels, askLevels, snapshotTime, valid, age |
| DetectorConfig | priceCoordinate, windows, fitMethod, tolerance, contactRules, minimumWidth, compressionBounds, dedupRule, configHash |
| Candidate | windowStart, observedUntil, detectedAt, rawFit, geometry, fitDiagnostics, scale, rejectionReason |
| Event | eventId, marketId, detectorVersion, dataVersion, candidateId, frozenGeometry, decisionTime, featureCutoff, contextWindowIds |
| FeatureVector | eventId, featureVersion, asOf, namedValues, units, missingReasons |
| Outcome | eventId, labelVersion, horizon, direction, firstHitTime, ambiguity, censorReason, realizedPathStatistics, labelAvailableAt |
| Experiment | experimentId, hypotheses, data/config/code hashes, splitBounds, seeds, metrics, artifactPaths, resultStatus |

Kandidaten und Ereignisse nicht überschreiben, wenn ein späteres Fenster eine andere Schätzung liefert. Eine spätere Schätzung ist eine neue Beobachtung. Die für ein Ereignis fixierten Parameter und seine historische Informationsgrenze bleiben reproduzierbar.

## 4. Qualitätssicherung

- OHLC-Konsistenz: High mindestens Open/Close, Low höchstens Open/Close, High mindestens Low; positive Rohpreise, nichtnegative Mengen.
- L2: Snapshot + sequenzielle Updates; bei Sequenzlücke Re-Snapshot und ungültigen Zwischenbereich kennzeichnen. Gekreuzte oder veraltete Bücher nach Feedregeln prüfen.
- Trade-Duplikate durch stabile Events/Sequenzen erkennen; keine Bereinigung anhand späterer Preisentwicklung.
- Stufe A und Stufe C getrennt auswerten, weil unterschiedliche historische Abdeckung sonst Selektionsverzerrung erzeugt.
- Outlier-Regeln im Voraus protokollieren; echte extreme Bewegungen nicht allein als „Fehler“ löschen.
- Resampling, Zeitabgleich und Tickänderungen dokumentieren. Eine Zeitreihe mit unklarer Reihenfolge nicht für First-Passage-Messung freigeben.

## 5. Datenherkunft und Veröffentlichbarkeit

Manifest je Rohdatensatz: Quelle und Abrufverfahren, Zeitbereich, Instrument, Zeitzone, Auflösung, Lizenz/Nutzungsbedingungen, Hash und bekannte Lücken. Öffentliche Repo-Dokumentation enthält nur zulässige Beispiele, Schemata, Code und aggregierte Ergebnisse. Keine Zugangsdaten, privaten Accountinformationen oder ungeprüft weiterverbreiteten Rohdaten.

Eine initiale Börse und aktuelle API-Endpunkte werden hier absichtlich nicht festgeschrieben. Vor Implementierung sind offizielle Schnittstellendokumentation, historische Verfügbarkeit, Gebühren- und Kontraktregeln zu prüfen.

## 6. Chronologie als harte Invariante

Für jede Prognose am Zeitpunkt $`t_{d}`$ gilt: alle Merkmale wurden spätestens zu $`t_{d}`$ beobachtet und waren zu diesem Zeitpunkt verfügbar. Outcome-Daten dürfen erst nach dem entsprechenden zukünftigen Horizont zusammengeführt werden. Rohdaten, Kandidaten, Features und Outcomes getrennt verwalten; die Auswahl der Kandidaten darf niemals auf Outcomes zugreifen.
