# 05 – Reproduzierbare kausale Erkennung

## 1. Was der Detektor leisten soll

Für jeden Entscheidungszeitpunkt $t_d$ liefert ein Detektor aus dem bereits verfügbaren Datenfenster Kandidaten mit zwei geschätzten Geraden, Gütemaßen und einer eindeutigen Entscheidung. Zunächst zählt ausschließlich Konvergenz. Er sagt nichts über die künftige Ausbruchsrichtung. Fenster, Parameter und Ablehnungsgründe werden gespeichert – auch bei keinem Treffer.

Eine visuelle Nachzeichnung von historischen Dreiecken dient zur explorativen Veranschaulichung, darf aber nicht mit live erkannten Ereignissen verwechselt werden.

## 2. Fenster und Preisdefinition

Für den ersten Pilotversuch werden abgeschlossene OHLCV-Kerzen eines einzelnen Instruments verwendet. Obere Stützwerte $h_i$ sind Highs, untere $l_i$ Lows, repräsentativer innerer Preis $p_i$ ist Close. Für L1-Daten lassen sich stattdessen Midquote-Samples und Intervall-Extrema bilden. Die Preisgeometrie ist jeweils separat zu katalogisieren. Zeitpunkte $s_i$ sind Kerzenendzeiten relativ zum linken Rand (High/Low-Zeit innerhalb einer Kerze unbekannt).

Für jede vorab gewählte Fensterlänge $N$ betrachtet man die letzten $N$ vollständigen, gültigen Kerzen bis $t_d$; Ende des Datenfensters und Kompressionsende sind nicht notwendigerweise identisch. Fragen nach verschiedenen möglichen Anfangspunkten werden durch Fensterlängen abgedeckt, nicht durch zukünftige Ausbruchsergebnisse.

## 3. Gemeinsame robuste Hüllenschätzung

Erster implementierbarer Kandidat: lineare Quantilregression für die Randlinien mit gemeinsamer Randbedingung. Für ein Quantil $\eta$ verwende

$$
\rho_\eta(e)=e(\eta-\mathbf{1}_{e<0})
$$

Minimiere über $M_0,A_0,m,c$:

$$
\sum_i\left[\rho_{\eta_u}(h_i-U(s_i))+\rho_{\eta_l}(l_i-L(s_i))\right]
$$

mit $\eta_u>\eta_l$ und $A(s_1),A(s_N)\ge A_{\min}>0$. Ein symmetrisches Quantilpaar ist eine Startwahl. Positive Breite an beiden Enden impliziert wegen Linearität positive Breite dazwischen. **Konvergenz nicht im Fit erzwingen:** erst den frei (bis auf Breite) geschätzten Korridor klassifizieren; sonst erzeugt man in beliebigem Rauschen scheinbare Kompressionen. Das lineare konvexe Optimierungsproblem kann als LP formuliert werden; bei Mehrdeutigkeit eine feste deterministische sekundäre Regel nutzen (z. B. kleinste quadratische Parameternorm in normalisierten Koordinaten).

Alternative Fit-Methoden: bestätigte lokale Extrempunkte (Pivot-Regression), robuste Hüllenlinien/konvexe Hüllen, stückweise lineare Modelle. Ein Pivot benötigt bei symmetrischer Suche $K$ spätere Beobachtungen zur Bestätigung und ist erst dann verfügbar. Alle Varianten werden als eigene Detektorversion bewertet.

## 4. Zulassungskriterien

Seien $D=s_N-s_1$, $A_{\mathrm{start}}=A(s_1)$, $A_D=A(s_N)$, $q=A_D/A_{\mathrm{start}}$; $S>0$ ein robuster Fensterskalenwert (Pilot: Median der High-Low-Spannen, mindestens ein Tick im jeweiligen Koordinatensystem). $\epsilon$ ist eine absolute Preistoleranz aus dieser Skala. Mindestbreite, relative Fortschrittsgrenzen und Schätzgüte sind konfigurierbar.

Formale Zulassung:

- Vollständige konsistente Daten, mindestens $N_{\min}$ Beobachtungen, positive Dauer.
- Beide Randamplituden größer als Mindestbreite; netto deutliche Verengung, $c<0$ und $q_{\min}\le q\le q_{\max}<1$. Keine Spitze im beobachteten Fenster.
- Ausreichend Hüllenüberdeckung:

$$
C=\frac1N\sum_i\mathbf{1}_{l_i\ge L(s_i)-\epsilon,\ h_i\le U(s_i)+\epsilon}
$$

- Normierter Randüberschreitungsfehler:

$$
E=\frac1{NS}\sum_i\left[\max(0,L(s_i)-l_i)+\max(0,h_i-U(s_i))\right]
$$

- Kontakte beider Seiten: obere Kontakte bei $|h_i-U(s_i)|\le\epsilon$, untere entsprechend. Mehrere konsekutive Kontakte zu einem Kontaktblock verschmelzen. Auf beiden Seiten mindestens die festgelegte Anzahl zeitlich getrennter Blöcke; nicht nur ein einziges Ereignis am Rand. Bei gleichzeitigem oberen und unteren Kontakt einer Kerze darf die unbekannte Reihenfolge nicht geraten werden.
- Verteilung der Kontakte über das Fenster: erste und zweite Hälfte sollen zusammen beide Seiten abdecken (Pilot: jede Seite mindestens ein Kontaktblock in jeder Hälfte, wenn genügend Beobachtungen vorhanden).
- Nachweis der Innenbewegung: nach Zusammenfassen eindeutiger Kontaktblöcke mindestens die vorab festgelegte Zahl von Seitenwechseln. Doppeldeutige Kerzen dabei nicht als Wechsel zählen. Dieser zusätzliche Filter ist eine Arbeitsannahme und wird in einer Ablationsstudie separat geprüft.
- Endpunkte des Fits und tatsächliche Preise, insbesondere $z_D$, auf Plausibilität überprüfen; ein bereits weit außerhalb liegender Close darf kein neu erkanntes intaktes Dreieck werden.

Kontakte sollen verhindern, dass ein überbreiter Trichter jede beliebige Kurve einschließt. Fit-Güte ist kein Handelsgütewert. Vergleich verschiedener Modelle (konstante Breite, linear, exponentiell) mit gleicher Datenbasis und geeigneter Gütemaß-Penalisierung; keine bevorzugte Naturerklärung allein aus einer guten Geradenanpassung.

## 5. Vorläufige Pilot-Konfiguration (nicht optimiert)

| Parameter | Startwert |
|---|---|
| Auflösung | 1 min |
| Fensterlängen | 30, 60, 120, 240 abgeschlossene Kerzen |
| Quantile | 0,9 und 0,1 |
| Endbreite | mindestens 10 lokale Preisticks (entspricht 5 Ticks Halbbreite) und mindestens $S$ |
| $q$ | 0,2 bis 0,8 |
| $\epsilon$ | $0,5S$ |
| Mindestüberdeckung $C$ | 0,8 |
| maximaler Fehler $E$ | 0,3 |
| Kontaktblöcke | mindestens 2 pro Seite, Kontaktblocklänge mindestens 1; neuer Block nach mindestens 1 kontaktfreier Kerze |
| Seitenwechsel | mindestens 2 eindeutige Wechsel |
| Endlage | $\lvert z_D\rvert\le1+\epsilon/A_D$ |

Die Zahlen sind **vorgeschlagene Startwerte für Softwaretests**, nicht empirisch validierte Schwellen. Bereits bei einer milden Variation müssen Kandidatenqualität und Häufigkeit dokumentiert werden. Für andere Auflösungen eine explizite neue Konfiguration anlegen; nicht stillschweigend Schwellen ändern.

## 6. Mehrskaligkeit und Ereignis-Deduplikation

Ein echtes Phänomen kann in mehreren überlappenden Fenstern sichtbar sein. Zähle nicht jede Kerze mit Treffer als unabhängige Formation. Für Version 0.1:

1. Bewerte alle Fenster gleichzeitig zu $t_d$.
2. Unter gültigen Kandidaten sortiere deterministisch absteigend nach $C$, dann aufsteigend nach $E$, dann absteigend nach Anzahl eindeutiger Kontaktblöcke, danach längeres Fenster, danach stabile Kandidaten-ID. Pro Markt und Auflösung höchstens ein neues Hauptereignis zum Zeitpunkt $t_d$.
3. Sobald ein Hauptereignis registriert ist, fixiere es mit seiner Geometrie, auch wenn spätere Fits besser aussehen.
4. Solange sein vorab bestimmter Outcome-Horizont läuft, weitere Kandidaten derselben Auflösung als verfolgende Beobachtungen markieren, nicht als neues Hauptereignis labeln. Diese Sperre endet unabhängig vom späteren Outcome zum fixen Horizont.
5. Werden später mehrere Auflösungen untersucht, Ereignisse anhand verfügbarer Daten und Fensterüberlappung gruppieren und statistische Abhängigkeit berücksichtigen. Keine rückwirkende Auswahl des „schönsten“ Dreiecks.

Optional Forschungszweig mit objektiver Clusterung über historische Treffer; klar als retrospektiv kennzeichnen. Ergebnisse solcher Kataloge nicht mit kausalen Prognoseresultaten mischen.

## 7. Pseudocode (Vertrag, keine Implementierung)

~~~text
for each newly available complete observation:
    candidates = []
    for each configured window:
        validate chronology and input data
        fit positive-width upper and lower lines
        derive geometry and diagnostics
        record candidate and rejection reasons
        if all acceptance rules pass:
            candidates.add(candidate)
    if no active fixed-horizon primary event and candidates not empty:
        choose deterministic best candidate
        freeze parameters and feature cutoff
        assign event ID and predetermined outcome horizon
    append tracking snapshots without changing frozen events
~~~

Anstelle von „schöne Dreiecke gefunden“ veröffentlicht das Experiment eine Treffer-/Ablehnungsstatistik, Qualitätsverteilungen, eine kleine zufällige Stichprobe positiver Fälle und ebenso zufällige Negativfälle.

## 8. Synthetische Verifikation

- Perfekter konvergierender Korridor mit alternierenden Randkontakten: Sollparameter aus [Geometrie](01_GEOMETRIE.md).
- Je ein steigender, symmetrischer und fallender Korridor mit gleichen $k,A_0$: Klassifikation und invariantes $q$ prüfen.
- Paralleler und expandierender Korridor: kein primärer Kompressionstreffer, auch wenn die Hüllenüberdeckung hoch ist.
- Kompression ohne Anlaufen beider Seiten: Kontaktfilter muss ablehnen.
- Ausreißer, Seitwärtsrauschen, monotone Trendbewegung und Gaps: definierte Qualitäts-/Ablehnungsreaktionen.
- Fast parallele Linien und nahezu null Breite: keine instabile oder unendliche Spitze akzeptieren.
- Verschobene/skalierte Daten (mit mitskalierten absoluten Toleranzen): Strukturparameter müssen gleich bleiben.
- Zukunftsdaten nach $t_d$ beliebig austauschen: frühere Kandidaten, Features und Ereignis-IDs müssen unverändert bleiben.
- Mehrere überlappende Fenster: nur ein Hauptereignis je Sperrintervall.

Rauschbasierte Nullsimulationen müssen zusätzlich die Falschmeldungsrate schätzen; ein korrekter Test auf einem idealen Dreieck beweist nicht, dass die Erkennung in realen Daten selektiv ist.
