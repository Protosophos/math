# 08 – Ökonomische Validierung und Risikogrenzen

## 1. Prognosegüte ist nicht Handelserfolg

Selbst eine gute probabilistische Beschreibung der Kompressionsauflösung reicht für einen ökonomischen Vorteil nicht aus. Relevant sind auch die Größe der Bewegung, Ausführbarkeit, Zeit bis zur Bewegung, negative Ausschläge und sämtliche Kosten.

Ein Richtungsklassifikator kann eine hohe Trefferzahl besitzen und dennoch einen negativen Erwartungswert aufweisen. Umgekehrt bedeutet eine mathematische Schönheit oder ein geometrischer Zusammenhang nicht, dass die Informationen nicht bereits in den Marktpreisen enthalten sind.

## 2. Messung eines hypothetischen ökonomischen Effekts

Erst nach positiver unabhängiger Prognosevalidierung eine klar definierte, rein simulierte Entscheidungsregel untersuchen. Modell und Regel werden vor dem Simulations-Test fixiert. „Keine Aktion“ bleibt zulässig und gehört zur Ergebnisstatistik.

Für eine hypothetische Position mit vorzeichenbehafteter Menge $`Q`$, Ein- und Ausführungspreisen $`P_{\mathrm{in}},P_{\mathrm{out}}`$ im linearen Basis-/Quote-Modell:

```math
\mathrm{PnL}_{\mathrm{net}}=
Q(P_{\mathrm{out}}-P_{\mathrm{in}})-F-C_{\mathrm{extra}}
```

$`F`$ sind explizite Gebühren; $`C_{\mathrm{extra}}`$ weitere nicht bereits in Ausführungspreisen enthaltene Kosten (z. B. Funding mit korrektem Vorzeichen, Finanzierung). Spread und Slippage sind bei tatsächlicher/simulierter Bid-/Ask-Ausführung bereits in den Preisen erfasst; nicht doppelt abziehen. Inverse Kontrakte benötigen eine eigene korrekte Abrechnungsfunktion.

Symbolische Erwartungswertzerlegung, keine behaupteten Parameter:

```math
\mathrm E[\mathrm{PnL}_{\mathrm{net}}]=\sum_{j}P(Y=j)\mathrm E[\mathrm{PnL}_{\mathrm{net}}\mid Y=j]
```

Klassen UP/DOWN/NONE umfassen den kompletten Horizont, und Kosten können auch bei NONE entstehen. Zensierung und nicht ausführbare Ereignisse werden gesondert behandelt. Keine Auswahl ausschließlich profitabler oder gefüllter hypothetischer Positionen.

## 3. Ausführungsmodell

- Prognosezeit und erstmögliche simulierte Ausführung strikt trennen. Marktorder bezahlt die passende Buchseite; Midquote/Close allein ist keine garantierte Ausführung.
- Tiefe, Größe, Spread, Latenz und Slippage bei der Simulation berücksichtigen. Mit OHLCV keine intrabar-exakten Fills, keine korrekte Warteschlangenposition und keine günstige unbekannte Reihenfolge behaupten. Konservative Kostenannahmen und Sensitivitätsbereiche deklarieren.
- Limitorder-Ausführung nicht bereits bei Berührung des Preises annehmen; Queue und mögliche Teilausführung modellieren oder bewusst kein Limit-Fill-Modell aus OHLCV vortäuschen.
- Futures zusätzlich mit Kontrakttyp, Funding, Marginregeln, Markpreis, Liquidationsmechanik und möglichen Gaps rechnen, sofern eine spätere Forschung dies untersucht. Stops garantieren weder einen bestimmten Ausführungspreis noch den Ausschluss einer Liquidation.
- Gebühren, Funding und Regeln aus dem tatsächlichen Markt und Zeitraum verwenden, nicht pauschal heutige Werte auf historische Daten übertragen.

Primärer wirtschaftlicher Simulationstest: ungehebelte, standardisierte Exposition, keine Annahme unbegrenzter Liquidität, keine reale Orderausführung. Diese Festlegung ist eine konservative Forschungsentscheidung und keine individuelle Anlageempfehlung.

## 4. Metriken und Kontrollen

Bericht: Brutto/Netto-Erwartungswert pro Ereignis, Gesamtergebnis, Anteil nicht ausgeführter Aktionen, Exposition, Turnover, Verlustquantile, maximaler Drawdown, Gewinn-/Verlustverteilung, Kostenstruktur, zeitliche Stabilität und Unsicherheitsintervalle. Zeitnormierte Kennzahlen nur bei korrekt definierter Kapitalbasis und Beobachtungsdauer; bei vielen Varianten Auswahlverzerrung ausdrücklich berücksichtigen.

Vergleich: keine Aktion (Nettoergebnis null), einfache Regeln auf Basis von Vortrend/Volatilität mit vergleichbarer Exposition und Kosten, bei Bedarf zufällige Richtungsreferenz. Realistische Kosten pessimistisch variieren, einschließlich schlechter Liquidität und längerer Latenzen. Abhängigkeiten über überlappende Positionen und Kapitalbindung in der Simulation abbilden.

## 5. Freigabestufen

| Stufe | Anforderung |
|---|---|
| G0 | deterministische Geometrie und synthetische Regressionstests bestanden |
| G1 | ausreichende, qualitätsgesicherte reale Ereignisstichprobe |
| G2 | unabhängige Prognosegüte über einfacher Baseline, relevante Effektgröße und Unsicherheit dokumentiert |
| G3 | zeitübergreifende Replikation, robuste Kalibrierung und stabile Ergebnisse |
| G4 | nettopositiver hypothetischer Effekt nach realistischen Kosten, Vergleich zu keiner Aktion und Stresssimulation |
| G5 | unabhängiger prospektiver Paper-/Shadow-Test mit unverändertem Modell, dokumentierten Fehlschlägen und Driftkontrolle |

Eine Stufe wird nicht übersprungen; bei fehlender Evidenz gilt „offen“ oder „nicht bestanden“. Keine Freigabe realer oder gehebelter Positionen durch dieses Forschungsdokument. Ein positiver Backtest garantiert auch nach G5 keine künftigen Gewinne; er kann durch Regimewechsel und Modellfehler scheitern.

## 6. Forschungsgrenze

Ziel ist es, einen möglichen wiederholbaren Informationsvorteil nachweisbar zu machen oder zu widerlegen. Falls kein zusätzlicher Nettonutzen erkennbar ist, die Strategie nicht weiter optimieren, bis zufällig ein positiver Test entsteht; stattdessen Hypothese verwerfen oder auf neuen Daten eine klar benannte alternative Hypothese prüfen.
