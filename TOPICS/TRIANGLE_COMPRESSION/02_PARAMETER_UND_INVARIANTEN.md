# 02 – Parameterraum, Normalisierung und Invarianten

## 1. Transformation der Steigungen

```math
\begin{pmatrix}m\\c\end{pmatrix}
=\frac12\begin{pmatrix}1&1\\1&-1\end{pmatrix}
\begin{pmatrix}a_{u}\\a_{l}\end{pmatrix}
```

Die Matrix skaliert eine orthogonale Transformation. Sie trennt den gemeinsamen (gleichgerichteten) und den gegenläufigen Anteil. Mit $`\sqrt2m`$ und $`\sqrt2c`$ entsteht eine orthonormale Basis im rein algebraischen Steigungsraum.

```math
a_{u}^{2}+a_{l}^{2}=2(m^{2}+c^{2}),\qquad a_{u}a_{l}=m^{2}-c^{2}
```

Der Steigungsraum wird durch $`c=0`$ in Kompression und Expansion geteilt. Die Diagonalen $`m=\pm c`$ trennen gleichgerichtete von gegenläufigen Randbewegungen. Auf der Kompressionshalbebene entsprechen die Strahlen $`m=r|c|`$ den Formklassen aus [Geometrie](01_GEOMETRIE.md).

Analogie zur S-Ebene: Hier ist die vertikale Achse eine Änderung der Hüllenbreite, nicht die imaginäre Frequenzachse einer komplexen Zahl. Das Diagramm ist ein reeller Parameterraum. Frequenz wird als eigenständige dritte Größe ergänzt.

## 2. Messkatalog

Sei $`D>0`$ die beobachtete Dauer vom Fensterbeginn bis zur Erkennung, $`A_{D}=A(D)>0`$. $`S_{p}`$ sei ein vorab festgelegter positiver Preismaßstab (z. B. Startpreis bei positiven Rohpreisen oder robuste Schwankungsbreite), $`\Delta t`$ die Stichprobenzeit. Rauschen und Tickgröße werden gesondert behandelt.

| Symbol | Definition | Einheit / Rolle |
|---|---|---|
| $`M_{0}`$ | initiale Mitte | Preis |
| $`A_{0}`$ | initiale halbe Breite | Preis |
| $`m`$ | Änderung der Mitte | Preis/Zeit |
| $`k=-c`$ | absolute Verengung | Preis/Zeit |
| $`r=m/k`$ | gerichtete Form | dimensionslos |
| $`T_{*}=A_{0}/k`$ | theoretische Gesamtdauer | Zeit |
| $`T_{\mathrm{rest}}=A_{D}/k`$ | theoretische Restdauer | Zeit |
| $`q=A_{D}/A_{0}`$ | verbleibender Breitenanteil | dimensionslos |
| $`f=D/T_{*}=1-q`$ | geometrischer Fortschritt | dimensionslos |
| $`\sigma_{A}=-k/A_{D}`$ | relative Breitenänderung | inverse Zeit |
| $`\Gamma=k/A_{D}`$ | positive momentane Verengungsrate | inverse Zeit |
| $`w=2A_{D}/S_{p}`$ | relative aktuelle Breite | dimensionslos |
| $`mD/S_{p}`$ | relative Trendverschiebung | dimensionslos |
| $`kD/S_{p}`$ | relative absolute Verengung | dimensionslos |
| $`z=(p-M)/A`$ | momentane relative Lage | dimensionslos |
| $`\Delta t/T_{*}`$ | relative Zeitauflösung | dimensionslos |
| $`A_{D}/\delta_{p}`$ | Amplitude in Preisticks | dimensionslos; $`\delta_{p}`$ lokaler Tick |

Mehrere dieser Größen sind algebraisch abhängig. Sie gehören nicht unbesehen gleichzeitig in ein Regressionsmodell. Beispielsweise $`q+f=1`$, $`\Gamma=1/T_{\mathrm{rest}}`$, $`mD/S_{p}=rkD/S_{p}`$. Ableitungen aus denselben vier Parametern sind keine unabhängigen Messungen.

## 3. Transformationen

Für $`t'=\alpha t+\beta`$, $`p'=\lambda p+\mu`$ mit $`\alpha,\lambda>0`$ gilt im neuen Koordinatensystem

```math
A'=\lambda A,\qquad m'=\frac{\lambda}{\alpha}m,\qquad k'=\frac{\lambda}{\alpha}k
```

```math
r'=r,\quad q'=q,\quad z'=z,\quad f'=f
```

```math
T'_{\mathrm{rest}}=\alpha T_{\mathrm{rest}},\qquad
\Gamma'=\Gamma/\alpha
```

Die positive affine Preistransformation (einschließlich Verschiebung des Nullpunkts) verändert also die absoluten Größen, nicht die genannten Form- und Lageinvarianten. Relative Maße mit $`S_{p}=M_{0}`$ sind dagegen nur gegenüber multiplikativer Skalierung invariant. Flächen skalieren mit $`\alpha\lambda`$.

Bei vertikaler Spiegelung $`p'=\mu-p`$ werden obere und untere Grenze vertauscht: $`M'=\mu-M`$, $`m'=-m`$, $`k'=k`$, $`r'=-r`$, $`z'=-z`$. Richtung und Ausbruchslabel sind dann dual; ob der reale Markt diese Symmetrie statistisch besitzt, ist offen.

Eine Zeitumkehr vertauscht Kompression und Expansion, ist aber keine zulässige kausale Datenoperation. Sie kann als synthetischer Geometrietest dienen.

## 4. Alternative Darstellungen

- **Rohpreis:** Gebilde in Einheiten des gehandelten Paares, Preisstufen und Tickbezug sind transparent.
- **Logpreis:** $`p=\ln(P/P_{\mathrm{ref}})`$ für $`P,P_{\mathrm{ref}}>0`$; additive Bewegungen entsprechen relativen Preisverhältnissen. Gerade Linien im Logpreis sind exponentiell im Rohpreis. Eine lineare Rohpreishülle wird deshalb im Allgemeinen nicht exakt in eine lineare Loghülle überführt. Detektion und Ergebnisse nach Koordinate getrennt führen.
- **Kanonisches Dreieck:** Achsen $`x,y`$ aus [Geometrie](01_GEOMETRIE.md), Formparameter $`r`$, gemeinsame Spitze bei $`(1,r)`$.
- **Trendbereinigte Normalform:** $`y-rx`$ mit Grenzen $`\pm(1-x)`$.
- **Normierte Fluktuation:** $`z`$ im dimensionslosen Korridor, mit Zeit $`x`$ oder realer Zeit. Geeignet für den Vergleich der inneren Bewegungsmuster.
- **Parameterdiagramme:** $`(m,c)`$ mit Einheiten; $`(r,q)`$ für Form und Fortschritt; $`(r,\Delta t\Gamma)`$ für Form und relative momentane Verengung; jeweils mit klarer Gültigkeitsmaske.
- **Phasendarstellung:** $`(z,\Delta z/\Delta t)`$ oder $`(z,\Delta z/\Delta x)`$ als beobachtete Zustandsprojektion, keine Behauptung einer mechanischen Phasenraumstruktur.

Winkel der Chartgeraden sind ohne feste Zeit-Preis-Skalierung keine Invariante. Bei dimensionslosen Achsen können Winkel zum Visualisieren definiert werden; $`r`$ ist robuster als ein Winkel in Bildschirmkoordinaten.

## 5. Bewegung innerhalb der Hülle

Aus $`p=M+Az`$ folgt für differenzierbare Verläufe:

```math
\dot p=m-kz+A\dot z
```

```math
\dot z=\frac{\dot p-m+kz}{A}
```

Identität: Eine beobachtete Preisänderung zerfällt in Mittenbewegung, Hüllenverengung und Bewegung relativ zur Hülle. Bei diskreten oder springenden Preisen verwendet man stattdessen die exakte Differenz

```math
p_{i+1}-p_{i}=(M_{i+1}-M_{i})+(A_{i+1}-A_{i})z_{i}+A_{i+1}(z_{i+1}-z_{i})
```

Diese Zerlegung liefert keine Kräftegleichung. Insbesondere kann $`\dot z`$ allein durch die Verengung anwachsen, ohne einen realen Kaufdruckanstieg.

## 6. Schätzunsicherheit

Grenzsteigungen und Achsenabschnitte besitzen statistische Unsicherheit. Nahe $`k=0`$ sind Quotienten wie $`r`$ oder $`T_{*}`$ instabil. Neben Punktschätzungen werden Sensitivität gegenüber Fenstergrenzen, Toleranzen und Stützpunkten sowie zeitabhängige Bootstrap-Intervalle (sofern sinnvoll) gespeichert. Unsichere Klassifikationen dürfen als solche markiert werden statt in eine Klasse erzwungen zu werden.

Für numerische Vergleiche wird die Nulltoleranz für $`c`$ an Tickgröße, Fensterdauer und Schätzunsicherheit gebunden; eine winzige negative Schätzung zählt nicht automatisch als Kompression. Für $`A\le0`$, ungültige Daten oder nicht bestimmbare Maßstäbe sind abgeleitete Größen undefiniert, nicht null.

## Offene Anschlüsse

- Welche Forminvarianten behalten bei wechselnden Handelszeitskalen Prognoseinformation?
- Welche Eigenschaften verändern sich bei Logtransformation systematisch?
- Lässt sich eine nichtlineare Hüllkurve durch lokale $`M,A,c`$-Koordinaten beschreiben, ohne den linearen Spezialfall zu verwischen?
