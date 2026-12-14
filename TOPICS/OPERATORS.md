# Operatoren

*Strukturelle Untersuchung · Arbeitsfassung · 2026-12-13*

**Leitfrage:** Wie entstehen Operationen auseinander, und welche Strukturen bleiben bei ihrer Transformation erhalten?

## 1. Successor und Zählen

Die Nachfolgerabbildung auf den natürlichen Zahlen einschließlich Null:

$$
S(n)=n+1
$$

Zählen ist wiederholte Anwendung des Successors:

$$
0\xrightarrow{S}1\xrightarrow{S}2\xrightarrow{S}3\xrightarrow{S}\cdots
$$

$$
S^{\circ 0}=\mathrm{id},\qquad S^{\circ n}(a)=a+n
$$

Die hochgestellte Iterationszahl bezeichnet Verkettung, keine numerische Potenz. Auf den ganzen Zahlen besitzt der Successor eine Umkehrabbildung, aber keinen Fixpunkt.

## 2. Operatorhierarchie

Jede Stufe entsteht durch Wiederholung einer Abbildung der vorherigen Stufe. Für positive Basen und natürliche Wiederholungszahlen einschließlich Null:

| Stufe | Rekursion | Startwert |
|---|---|---|
| Addition | $a+(n+1)=S(a+n)$ | $a+0=a$ |
| Multiplikation | $a(n+1)=an+a$ | $a\cdot0=0$ |
| Potenzierung | $a^{n+1}=a^n\cdot a$ | $a^0=1$ |
| Tetration | $T_{n+1}(a)=a^{T_n(a)}$ | $T_0(a)=1$ |

### Selbstverknüpfung

$$
\begin{aligned}
a+a&=2a\\
a\cdot a&=a^2\\
a^a&=T_2(a)
\end{aligned}
$$

**Ausgezeichnete Stelle:**

$$
2+2=2\cdot2=2^2=T_2(2)=4
$$

Gleiche Ergebnisse bedeuten nicht gleiche Operationen. Potenztürme sind rechtsassoziiert; nichtganzzahlige Iteration bleibt ein eigenes Forschungsproblem.

## 3. Reihen- und Paralleloperationen

Für positive reelle Operanden:

$$
\begin{aligned}
P(a,b)&=\frac{1}{\frac1a+\frac1b}=\frac{ab}{a+b}\\
D(a,b)&=\frac{1}{\frac1a-\frac1b}=\frac{ab}{b-a}
\end{aligned}
$$

| Operation | Verknüpfung | Selbstverknüpfung | Neutral |
|---|---|---|---|
| Reihensumme | $a+b$ | $2a$ | $0$ |
| Reihendifferenz | $a-b$ | $0$ | $0$ (rechts) |
| Multiplikation | $ab$ | $a^2$ | $1$ |
| Division | $\frac ab$ | $1$ | $1$ (rechts) |
| Parallelsumme | $P(a,b)$ | $\frac a2$ | $\infty$ |
| Paralleldifferenz | $D(a,b)$ | undefiniert | $\infty$ (rechts) |

Null und Unendlich sind hier gegebenenfalls Randwerte der erweiterten positiven Zahlengeraden. Die Paralleldifferenz kann negativ werden und ist bei gleichen Operanden undefiniert; ihre einseitigen Grenzwerte haben verschiedene Vorzeichen.

Addition, Multiplikation und Parallelsumme sind kommutativ und assoziativ; die drei zugehörigen Differenz- bzw. Divisionsoperationen im Allgemeinen nicht.

### Wiederholung gleicher Elemente

$$
\begin{aligned}
\underbrace{a+\cdots+a}_{n}&=na\\
\underbrace{a\parallel\cdots\parallel a}_{n}&=\frac an
\end{aligned}
\qquad(n\geq1)
$$

## 4. Dualität und Invarianten

### Die Kehrwertabbildung

$$
R(a)=\frac1a,\qquad R\circ R=\mathrm{id}
$$

$$
0\longleftrightarrow\infty,\qquad R(1)=1
$$

Null und Unendlich werden in der erweiterten positiven Zahlengeraden vertauscht. Eins ist der einzige positive Fixpunkt; im reellen bzw. komplexen Bereich ohne Null kommt minus Eins hinzu.

| Operation | Neutral | Absorbierend |
|---|---|---|
| Addition | $0$ | $\infty$ |
| Multiplikation | $1$ | $0$ |
| Parallelsumme | $\infty$ | $0$ |

Das Produkt aus Null und Unendlich bleibt unbestimmt.

### Dualität

$$
\begin{aligned}
R(a+b)&=P(R(a),R(b))\\
R(ab)&=R(a)R(b)\\
R(a-b)&=D(R(a),R(b))
\end{aligned}
$$

Die letzte Gleichung gilt bei verschiedenen positiven Operanden, mit Kehrwerten auch negativer Ergebnisse.

### Produktinvariante

$$
\boxed{(a+b)\,P(a,b)=ab}
$$

$$
(a,b)\longmapsto\left(a+b,\frac{ab}{a+b}\right)
$$

Das Produkt bleibt erhalten, ebenso die Summe der Logarithmen. Die Transformation unterscheidet die Reihenfolge der Operanden nicht.

$$
\ln(a+b)+\ln P(a,b)=\ln a+\ln b
$$

Weitere Beziehungen:

$$
\begin{aligned}
(a-b)D(a,b)&=-ab &&(a\ne b)\\
D(P(a,b),b)&=a\\
c(a+b)&=ca+cb\\
cP(a,b)&=P(ca,cb) &&(c>0)
\end{aligned}
$$

### Verbindung zu Mittelwerten

$$
A=\frac{a+b}{2},\qquad H=2P(a,b),\qquad G=\sqrt{ab}
$$

$$
\boxed{AH=G^2=ab}
$$

## 5. Operatorflächen

Arbeitsmodell: Eine binäre Operation erzeugt eine Fläche.

$$
z=F(x,y)
$$

Schnittkurven verschiedener Operatorflächen:

| Gleichheit | Schnittkurve in der Grundebene |
|---|---|
| $x+y=x-y$ | $y=0$ |
| $x+y=xy$ | $y=\frac{x}{x-1},\quad x\ne1$ |
| $x-y=xy$ | $y=\frac{x}{x+1},\quad x\ne-1$ |

### Diagonalschnitt

$$
x=y
$$

| Operator | Schnittfunktion |
|---|---|
| Addition | $z=2x$ |
| Subtraktion | $z=0$ |
| Multiplikation | $z=x^2$ |
| Division | $z=1,\quad x\ne0$ |
| Potenzierung | $z=x^x,\quad x>0$ |
| Parallelsumme | $z=\frac x2,\quad x>0$ |
| Paralleldifferenz | undefiniert |

Gemeinsamer Punkt von Addition, Multiplikation und Potenzierung:

$$
(x,y,z)=(2,2,4)
$$

Schnittpunkte gleicher Ergebnisse sind nicht automatisch Fixpunkte. Auffällige Flächen oder Schnittkurven müssen gesondert geprüft werden.

## 6. Verkettung und Fixpunkte

Ein Fixpunkt liegt auf der Identitätsgeraden.

$$
f(p)=p,\qquad y=x
$$

Gemeinsame Fixpunkte bleiben bei Verkettung erhalten:

$$
f(p)=g(p)=p
\quad\Longrightarrow\quad
(f\circ g)(p)=(g\circ f)(p)=p
$$

Bei differenzierbaren Funktionen:

$$
(f\circ g)'(p)=f'(p)g'(p)
$$

Beispiel:

$$
p=\frac{1+\sqrt{13}}2,\qquad
f(x)=x^2-3,\qquad g(x)=2x-p
$$

Beide Funktionen und ihre beiden Verkettungen fixieren diesen Punkt. Die Verkettungen sind im Allgemeinen verschieden. Selbstabbildungen eines gemeinsamen Bereichs, die einen Punkt fixieren, bilden ein Monoid; die bijektiven darunter eine Gruppe.

## 7. Richtungen und Orthogonalität

Für zwei Vektoren mit Beträgen und eingeschlossenem Winkel:

$$
\begin{aligned}
a&=\|\mathbf u\|,\qquad b=\|\mathbf v\|\\
\mathbf u\cdot\mathbf v&=ab\cos\theta\\
\|\mathbf u+\mathbf v\|^2&=a^2+b^2+2ab\cos\theta
\end{aligned}
$$

| Richtung | Winkel | Betrag der Summe |
|---|---|---|
| Gleichgerichtet | $0$ | $a+b$ |
| Orthogonal | $\frac{\pi}{2}$ | $\sqrt{a^2+b^2}$ |
| Gegenläufig | $\pi$ | $\lvert a-b\rvert$ |

Reelle Zahlen allein besitzen keine unabhängigen orthogonalen Richtungen.

### Parallelsumme als quadratisches Minimum

Die Parallelsumme ist kein Skalarprodukt. Für positive Operanden besteht jedoch folgende Verbindung zu quadratischen Formen:

$$
\boxed{P(a,b)=\min_{s+t=1}(as^2+bt^2)}
$$

Das Minimum wird erreicht bei

$$
s=\frac b{a+b},\qquad t=\frac a{a+b}.
$$

## 8. Offene Untersuchungen

- Wiederholung, Umkehrung und Selbstverknüpfung systematisch unterscheiden.
- Operatoren nach Definitionsbereich, Neutralität und Dualität ordnen.
- Ordnungsgebiete und Abstände zwischen Operatorflächen untersuchen.
- Produktinvarianten bei wiederholter Transformation von Zahlenpaaren prüfen.
- Orthogonale Addition und Parallelverknüpfung strukturell vergleichen.
- Potenzterme und kontinuierliche Iteration später separat ausarbeiten.

Die Gleichungen oben sind bekannte oder direkt überprüfbare Identitäten; die strukturelle Zusammenstellung ist unser Arbeitsmodell. Offene Fragen sind keine bewiesenen Aussagen.

Verwandtes Thema: [Physikalische Operator-Matrix](../OPERATOR_MATRIX.md) – Differential- und Integraloperatoren statt binärer Rechenoperationen.

## 9. Neue strukturelle Anschlüsse (2026-12-14)

Die Spiegelung $Tf(x)=f(-x)$ ist eine Involution. Ihre Eigenräume erlauben eine binäre Symmetrieinformation, deren Multiplikationsregel XOR entspricht. Die Ableitung vertauscht die beiden Paritätsklassen. Siehe [Symmetrien und Gruppen](SYMMETRY_GROUPS.md).

Faltung, Korrelation, Skalarprodukt und Integraloperatoren erweitern die Untersuchung von binären Zahlenoperationen auf Funktionen. Fourier übersetzt Faltung in Multiplikation und umgekehrt (mit Normierungsfaktor). Siehe [Analysis](ANALYSIS.md).

Die rationale Winkelverknüpfung $a\oplus b=(a+b)/(1-ab)$ ist ein weiteres Beispiel einer Gruppenoperation, die aus einem Koordinatenwechsel entsteht. Siehe [Rationale Trigonometrie](RATIONAL_TRIGONOMETRY.md).
