# 06 – Ereignisse, Vorgeschichte und Auflösung

## 1. Zeitstruktur

Jedes Ereignis entsteht live aus einem Kandidaten mit Fensterbeginn $`t_{0}`$, verfügbarer letzter Beobachtung und Entscheidungszeit $`t_{d}`$. Die geometrische Spitze $`t_{*}`$ ist eine Extrapolation. Die Zukunft wird erst nach Ablauf der vorher fixierten Horizonte mit dem Ereignis verbunden.

| Zone | Intervall relativ zur Erkennung | Funktion |
|---|---|---|
| Vorgeschichte | vor $`t_{0}`$ | Auslöser, Regime, vorherige Trends und Volatilität |
| Kompression | $`[t_{0},t_{d}]`$ | Form, innere Bewegung, Qualität, Druck/Bestandsänderung |
| Auflösung | nach $`t_{d}`$ | Richtung und Zeit des Ausbruchs, Größe, Rückkehr |
| Nachgeschichte | nach Auflösung bis fixem Horizont | Fortsetzung, Fehlausbruch, realisierte Bewegungen |

Zeitdauer $`D`$ bezeichnet die beobachtete Fensterdauer, nicht die unbekannte tatsächliche Gesamtdauer der Formation.

## 2. Vergleichbare Vorgeschichte

Speichere Merkmale für vorab gewählte Rückblickfenster, z. B. $`D/2,D,2D,4D`$ unmittelbar vor $`t_{0}`$. Bei diskreten Zeitpunkten auf ganze Intervalle abrunden und effektive Dauer dokumentieren. Auch zusätzlich feste Zeitfenster können sinnvoll sein; klassifiziere sie separat. Kein Aussuchen derjenigen Vorgeschichte, die gut zum späteren Label passt.

| Gruppe | Merkmale |
|---|---|
| Trend | Nettoänderung, robuste Steigung, Vorzeichen, Beschleunigung der geschätzten Mitte |
| Volatilität | Realized Volatility (Wurzel der Summe quadrierter Logrenditen), Kerzenspanne, Verhältnis kurz/lang |
| Aktivität | Volumen, Trades pro Zeit, zeitliches Volumenprofil, Verhältnis zum früheren Normalniveau |
| Geometrie | vorige Korridorbreite, Expansion/Parallelität/Kompression, relative Distanz zu früheren Extrema |
| Mikrostruktur (falls vorhanden) | Spread, Tiefe, Imbalance, Nettoabbau, aggressive Aktivität, Absorption |
| Externe Marktbeziehung (falls vorhanden) | Basis Spot/Perpetual, Funding, Open Interest, Lead-Lag mit Zeitqualität |
| Zeitregime | UTC-Tageszeit, Wochentag, Instrument, Datenperiode; auch Marktregime anhand nur vergangener Merkmale |

Fehlende Daten der Vorgeschichte getrennt markieren, nicht als ruhige Phase interpretieren. Die eigentliche Forschungsfrage ist auch *Entstehung* einer Kompression: Wie unterscheiden sich Zustände vor einem zukünftigen erstmals erkannten Ereignis von ähnlichen Zuständen ohne Ereignis? Beim Vorhersagetest beginnt die Information dann vor $`t_{0}`$; ein rückwirkend gewählter Zeitursprung wird nicht verschleiert.

## 3. Innere Bewegung

Für die Kompression erfassen: $`r,q,\Gamma,W`$, Residuen und Stützpunkte, Anzahl/Seite/Abstand der Grenzkontakte, Zeitanteil oberhalb der Mitte, Verlauf von $`z`$, relative Volumenzunahme, Nettorendite, Volatilität und bei ausreichenden Daten Frequenz oder Autokorrelation. Zeitprofile in gleich breiten Abschnitten der **beobachteten** Phase $`[t_{0},t_{d}]`$ vergleichen. Normierung auf den tatsächlichen künftigen Ausbruchszeitpunkt ist nur für retrospektive Analyse erlaubt.

Die absolute Bewegung kann abnehmen, während die normierte Bewegung zunimmt. Deshalb Roh- und normierte Werte getrennt speichern. Zeitanteile bei unregelmäßiger Abtastung zeitgewichten oder vorab regelmäßige Rasterung festlegen.

## 4. Zwei unterschiedliche Ausbruchsbegriffe

Eine schrumpfende Hülle erzeugt allein geometrisch eine immer kleinere Distanz zum Rand. Das Überschreiten einer fortgeschriebenen Linie beweist deshalb noch keine große Preisbewegung. Wir unterscheiden zwei Labels.

### G – geometrischer Austritt (diagnostisch)

Fortschreibung der zum Erkennungszeitpunkt fixierten Linien bis höchstens zur ersten Zeit, an der die Breite unter eine vorab definierte Mindestbreite fällt; niemals über die Spitze hinaus. Ein erstmaliger Close strikt über $`U(t)+\epsilon`$ bzw. unter $`L(t)-\epsilon`$ liefert den geometrischen Austritt. Für G gilt die kürzere der zulässigen Hüllendauer und des festen Horizonts; ohne Austritt dann Label „kein G-Austritt“ mit Expositionszeit. Ein zu kurzes gültiges Fenster gesondert markieren.

### B – substantielle Bewegung (primäres Ergebnis)

Zum Zeitpunkt $`t_{d}`$ fixiere **horizontale** Barrieren außerhalb der aktuellen geschätzten Randlinien:

```math
B^{+}=U(t_{d})+\delta,\qquad B^{-}=L(t_{d})-\delta
```

mit $`\delta>0`$ vorab definiert (Pilot: $`\delta=S`$ aus Detektorfenster). Das verhindert, dass ein bloß zusammenlaufender Rand bei gleichbleibendem Preis einen substanziellen Ausbruch vortäuscht. Schwellwerte und Methoden für unabhängige Volatilitäts- oder Tickbarrieren sind mögliche spätere Vergleichsdefinitionen.

Ein festes zukünftiges Zeitfenster $`H`$ (Pilot: $`D`$, auf volle Kerzen aufgerundet) endet bei $`t_{d}+H`$. Für die beobachtete Preisgröße $`p_{i}`$ nach $`t_{d}`$:

```math
\tau_{+}=\inf\{t_{i}>t_{d}:p_{i}\ge B^{+}\},\qquad
\tau_{-}=\inf\{t_{i}>t_{d}:p_{i}\le B^{-}\}
```

Nicht erreichte Barrieren erhalten den Wert $`\infty`$.

| Label | Regel |
|---|---|
| UP | $`\tau_{+}<\tau_{-}`$ und $`\tau_{+}\le t_{d}+H`$ |
| DOWN | $`\tau_{-}<\tau_{+}`$ und $`\tau_{-}\le t_{d}+H`$ |
| NONE | keine Barriere bis zum vollständigen Horizont erreicht |
| AMBIGUOUS | Reihenfolge bei gewählter Datenauflösung nicht feststellbar |
| CENSORED | Horizont/Beobachtung wegen Dataset-Ende oder Lücken nicht vollständig und zuvor kein eindeutiger First Hit |

Pilot verwendet Close für B und vermeidet damit gleichzeitige High/Low-Treffer innerhalb einer Kerze. Andere Varianten (Tickdaten; Intrabar-Extrema; Bestätigung durch mehrere aufeinanderfolgende Samples) brauchen eigene Label-Version. Intrabar-Variante: Wenn in derselben Kerze beide Barrieren erreicht werden, nicht willkürlich die günstige Reihenfolge unterstellen. NONE ist ein valides Ergebnis, nicht eine zu entfernende Beobachtung. AMBIGUOUS und CENSORED werden separat ausgewiesen.

B und G beantworten unterschiedliche Fragen. Ein Ereignis kann G-UP, aber B-DOWN sein. Zusätzliche Kennzahlen: First-Hit-Latenz, maximale absolute/relative Exkursion in beide Richtungen, Endrendite bei festem Horizont, Rückkehr in den fixierten Ursprungskorridor und zeitlicher Verlauf. Nach dem First Hit bleiben diese Pfadmerkmale eigenständige Outcomes; sie dürfen nicht rückwirkend die Kandidatenauswahl beeinflussen.

## 5. Vergleichsereignisse

Die Raten von UP/DOWN/NONE werden gegenüber Stichproben ohne Kompression untersucht. Ein Vergleichszeitpunkt muss zum damaligen Zeitpunkt als solcher bestimmbar sein; eine später auftretende Kompression ist kein Grund, ihn nachträglich zu löschen.

- Zufällige gleichmäßig verteilte Entscheidungszeitpunkte mit gleichem Markt, Datenauflösung und Horizont.
- Gematchte Kontrollfenster mit ähnlichen vergangenen Merkmalen (Volatilität, Breite, Trend, Tageszeit), aber ohne Konvergenz. Auswahl allein anhand bereits verfügbarer Features.
- Parallele und expandierende Korridore mit vergleichbarer Fit-Güte und Kontaktstruktur als strukturelle Kontrollgruppen.
- Für B auch unabhängige symmetrische, volatilitätsnormierte Barrieren um den Referenzpreis vergleichen, damit unterschiedliche anfängliche Abstände nicht allein scheinbare Richtungsinformation schaffen.

Das Matching, der Zufallsseed und die Auswahlregeln werden vorab festgelegt. Für eine Analyse der Entstehung von Kompression werden Kontrollfenster *vor* dem zukünftigen Erkennungszeitpunkt separat erzeugt.

## 6. Berichtsgrößen

Anzahl gescannter Fenster, Treffer, eindeutige Ereignisse, abgewiesene/überlappende Kandidaten, ungeklärte Datenbereiche und alle Outcome-Klassen. Verteilungen getrennt nach $`r`$-Klasse, Fortschritt, Dauer, Markt und Volatilitätsregime. Unsicherheitsintervalle und effektive Stichprobengröße berücksichtigen zeitliche Cluster.

Keine Auswahl nur erfolgreicher Ausbrüche. Eine Statistik, die an NONE vorbeiselektioniert, beantwortet höchstens eine bedingte Frage über bereits eingetretene Ausbrüche und nicht die live relevante Gesamtwahrscheinlichkeit.
