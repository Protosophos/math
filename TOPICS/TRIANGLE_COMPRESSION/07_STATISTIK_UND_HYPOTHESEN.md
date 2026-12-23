# 07 – Stochastik und falsifizierbare Hypothesen

## 1. Lernziel

Die Geometrie erzeugt eine Ereignismenge, nicht automatisch ein Prognosemodell. Für Ereignis $`e`$ sei $`X_{e}`$ der bis zur Entscheidung verfügbare Merkmalsvektor und $`Y_{e}`$ das später gemessene Ergebnis B aus [Ereignisse](06_EREIGNISSE_UND_UMGEBUNG.md). Für vollständig und eindeutig beobachtete Fälle:

```math
P(Y=+\mid X)+P(Y=-\mid X)+P(Y=0\mid X)=1
```

Wir trennen

```math
P(B\mid X)=P(Y=+\mid X)+P(Y=-\mid X)
```

und, sofern $`P(B\mid X)>0`$,

```math
P(+\mid B,X)=\frac{P(Y=+\mid X)}{P(B\mid X)}
```

Ein Modell kann gute Bewegungsprognosen und zugleich keine Richtungsinformation liefern. Abstände beider Barrieren vom Erkennungspreis sind stets zu berücksichtigen. CENSORED/AMBIGUOUS sind keine NONE-Fälle.

Alternativ: First-Passage-Prozess mit konkurrierenden Ereignissen (oben/unten), Beobachtungsende als Zensierung. Für jede Grenzrichtung kann eine kumulative Inzidenz über die Zeit geschätzt werden. Bei variierenden Horizonten oder informativen Datenlücken ist ein sorgfältiges Zeit-zu-Ereignis-Modell statt einfacher Klassenhäufigkeit nötig.

## 2. Hypothesenregister

Die Identitäten aus der Geometrie sind bewiesen im Modell; folgende Aussagen sind **offen**. Die erste Runde prüft Geometrie auf OHLCV. Mikrostrukturhypothesen sind gesonderte spätere Experimente.

| ID | alternative Hypothese | Null / Kontrolle |
|---|---|---|
| H1 | Vor einem Kompressionsereignis treten bestimmte Regime häufiger auf. | Gleichartige vorab bestimmte Zeitpunkte ohne Ereignis; keine zusätzliche Information über Kompressionsbeginn. |
| H2 | Kompressionsereignisse ändern die Häufigkeit substantieller Bewegung bei gleicher Volatilität und gleichen Barriereabständen. | Gematchte Kontrollfenster, parallele und expandierende Korridore. |
| H3 | $`r`$ trägt Richtungsinformation über Trend und Barriereasymmetrie hinaus. | Vortrend-/Barriere-Modell ohne $`r`$ ist gleich gut. |
| H4 | $`q`$ bzw. $`\Gamma`$ tragen Information über die Ausbruchslatenz bei. | Keine zusätzliche Latenzinformation nach Berücksichtigung von Dauer/Breite. |
| H5 | Abfolge, Lage und Häufigkeit normierter Randkontakte tragen Prognoseinformation. | Geometriemodell ohne innere Pfadmerkmale ist gleich gut. |
| H6 | Druck- und Tiefenindikatoren verbessern Prognosen innerhalb einer Kompression. | Geometrie- und Volatilitätsmodell ohne Mikrostruktur. |
| H7 | Zeitversetzte Signale oder kausale Faltungsmerkmale verbessern Vorhersagen. | Gleiches Modell ohne Lags/Kerne; einfache historische Glättung. |
| H8 | Forminvarianten und identifizierte Effekte übertragen sich auf andere Zeitmaßstäbe und Märkte. | Skill fällt außerhalb der Entdeckungsdomäne auf Baseline-Niveau. |

Jede Hypothese bekommt vor ihrer Bestätigungsstudie eine konkrete Zielvariable, Vergleichsmodell, Richtung oder zweiseitigen Test, minimale relevante Effektgröße, Auswertungsmetrik, Datenperioden, Signifikanzniveau und Korrekturplan. Der Registertext allein ist noch keine vollständige Präregistrierung.

Nicht jede geometrisch abhängige Größe wird als eigener Test behandelt. Zum Beispiel ist $`\Gamma`$ exakt der Kehrwert der geometrischen Restdauer und keine neue unabhängige Evidenz.

## 3. Nullmodelle und Baselines

- Empirische, nur auf Trainingsdaten geschätzte Klassenhäufigkeiten (gegebenenfalls nach vorab festgelegtem Regime).
- Einfache Baselines mit Barriereabständen, Volatilität, Vortrend und Dauer, ohne Kompressionsform.
- Symmetrische synthetische Random-Walk-Pfade, Driftmodelle und Modelle mit zeitvariabler Volatilität. Aus dem gegebenen Datenmodell künstliche Kerzen generieren; denselben Detektor und dieselben Outcome-Regeln einsetzen.
- Blockweise Resampling früherer Renditen (nicht Preisniveaus), um lokale Abhängigkeit/Volatilitätscluster teilweise zu erhalten. Modellannahmen und Blocklängen deklarieren.
- Permutationsprüfung mit zeitlich sinnvollen Blöcken oder verschobenen Merkmalen innerhalb geeigneter Perioden, nur wenn Austauschbarkeit unter der betrachteten Nullhypothese plausibel ist.

Random Walk bedeutet nicht allgemein $`50/50`$ für Barrieren mit ungleichen Distanzen oder endlichem Horizont. Eine 50-Prozent-Richtungsrate ist deshalb nicht universell die relevante Null. Auch ein Simulator ist kein vollständiges Modell des tatsächlichen Marktes.

## 4. Modellfamilien und Bewertung

Schrittfolge: einfache Häufigkeitstabellen einschließlich Unsicherheitsintervallen; dann regularisierte multinomiale logistische Regression oder getrennte Ausbruchs-/Richtungsmodelle; komplexere nichtlineare Verfahren nur bei nachweisbarem Mehrwert. Keine Modellkomplexität um ihrer selbst willen.

Für eine Gruppe von $`n`$ eindeutig vollständig beobachteten Ereignissen schätzen wir

```math
\hat p_{j}=\frac{n_{j}}{n},\qquad j\in\{+,-,0\}
```

Bei abhängigen Ereignissen sind naive binomiale Intervalle nicht ausreichend; verwende angemessene zeitblockbasierte Verfahren und melde die Clusterzahl. Kleine Zellen mit geringer Unterstützung nicht als präzise Wahrscheinlichkeiten ausgeben.

Für Vorhersagen $`\hat p_{e,j}`$ messen wir

```math
\mathrm{Brier}=\frac1n\sum_{e}\sum_{j}(\hat p_{e,j}-\mathbf{1}_{Y_{e}=j})^{2}
```

```math
\mathrm{LogLoss}=-\frac1n\sum_{e}\ln\hat p_{e,Y_{e}}
```

Beide kleiner = besser. Log-Loss ist bei der falschen sicheren Nullwahrscheinlichkeit unendlich; eine numerische Untergrenze gehört zur vorab festgelegten Modellspezifikation und muss korrekt renormiert werden. Primär: Out-of-sample-Brier-Differenz zur stärksten vorab definierten Baseline; sekundär: Log-Loss, Kalibrierung pro Klasse, Diskriminierung (z. B. AUC je Klasse), Abdeckung, Latenzfehler und Effektgrößen. Eine bessere Accuracy allein genügt nicht.

Kalibrierung bedeutet beispielsweise, dass bei hinreichend vielen Fällen mit vorausgesagter Wahrscheinlichkeit nahe 0,7 die Klasse ungefähr in 70 Prozent eintritt. Solche Zahlen sind illustrative Definitionen, keine Marktresultate.

## 5. Zeitlich sauberes Versuchsdesign

1. Rohdatenbereich und Datensatzversion einfrieren.
2. Explorationsbereich für Detektorentwicklung und Hypothesengenerierung; Ergebnisse als explorativ kennzeichnen.
3. Chronologische Training-/Validierungsblöcke (Walk-forward). Alle Skalierungen, Imputation, Hyperparameter, Feature-Auswahl und Kalibrierung ausschließlich mit Daten des jeweiligen Trainings-/Validierungsprozesses bestimmen.
4. Überlappungen an Splitgrenzen ausschließen: kein Trainingsereignis mit Outcome nach Trainingsgrenze; Feature-/Outcome-Überlappungen zwischen Blöcken gemäß vorab gewählter Purge-/Gap-Regel entfernen. Für konservative Pilottrennung mindestens größtes benötigtes Rückblickfenster plus größter Outcome-Horizont als Puffer zwischen den verwendeten Ereigniszeitpunkten.
5. Versiegelten chronologisch späteren Testblock genau einmal für festgeschriebene Primärkonfiguration öffnen; danach ist er für weitere Entwicklung kein unberührter Testdatensatz mehr.
6. Replikation in neuen Zeitabschnitten und getrennten Märkten/Skalen. Live-unverfügbare Daten bleiben ausgeschlossen.

Vorläufiger Pilot-Split: erste 60 Prozent der Zeit als Entwicklung/Training, folgende 20 Prozent Validierung, letzte 20 Prozent versiegelt; Puffer werden abgezogen. An realer Datenabdeckung und vorab berechneter Stichprobengröße anpassen, bevor der Test geöffnet wird. Keine Zufallsteilung einzelner Kerzen.

## 6. Unsicherheit, Mehrfachtests und negative Resultate

Effektstärke und Konfidenzintervall sind wichtiger als ein isolierter p-Wert. Verwende z. B. einen geeigneten Moving-Block-Bootstrap über chronologisch zusammenhängende Ereignisblöcke mit Sensitivitätsanalyse der Blocklänge. Bei nichtstationären Daten Ergebnisse auch getrennt nach Zeitblöcken veröffentlichen. Paarweiser Vergleich desselben Testereignisses zwischen Modell und Baseline.

Für wenige vorregistrierte primäre Hypothesen: familienweise Fehlerkontrolle (z. B. Holm). Für explorative große Merkmalsfamilien gegebenenfalls FDR-Kontrolle unter angemessenen Abhängigkeitsannahmen; vollständig dokumentierte Anzahl getesteter Varianten. Konfigurationssuche, Lag-Suche und nachträgliche Teilgruppen zählen als Tests. Negative Befunde, abstentions und verworfene Kandidaten werden nicht aus dem Forschungslog entfernt.

Stichprobenumfang vor Bestätigung anhand minimal relevanter Verbesserung, Klassenhäufigkeiten, zeitlicher Abhängigkeit und gewünschter Teststärke planen; nicht bis zu einem gerade signifikanten Ergebnis weitermessen. Ist ein Zeitraum zu klein für einen aussagekräftigen Test, Ergebnis als unbestimmt vermerken.

## 7. Erkenntnisgrenzen

Zeitliche Vorläufe und bedingte Verteilungen belegen keine Kausalität. Marktteilnehmer können auf dieselbe Information reagieren; Teilmärkte sind gekoppelt. Eine geschätzte Regelmäßigkeit kann bei anderen Regimen oder durch ihre Nutzung zerfallen. Es ist möglich, dass Kompressionsdreiecke in vielen zufälligen Pfaden entstehen und nach Kosten keinen Mehrwert haben. Das wäre ein reguläres wissenschaftliches Ergebnis.
