# Potenzterme und Tetration

*Strukturelle Untersuchung · Arbeitsfassung*

## 1. Potenzierung als Transformation

Für positive Basen gilt:

$$
a^x=e^{x\ln a},\qquad (a^x)^y=a^{xy}
$$

Die verschachtelte Potenz ist davon zu unterscheiden:

$$
a^{(x^y)}\ne(a^x)^y
$$

im Allgemeinen. Die geklammerte Form ist symmetrisch in den beiden Exponenten; ihre Niveaukurven sind für feste Basis ungleich Eins durch konstante Produkte bestimmt.

$$
xy=\frac{\ln z}{\ln a}
$$

Die Selbstpotenz besitzt die Darstellung

$$
x^x=e^{x\ln x},\qquad x>0.
$$

Ihr Minimum liegt bei $x=1/e$ und hat den Wert $e^{-1/e}$. Negative Argumente erfordern eine gesonderte reelle oder komplexe Definition.

## 2. Tetration und Verkettung

$$
F_a(x)=a^x,\qquad T_0(a)=1,\qquad T_{n+1}(a)=F_a(T_n(a))
$$

$$
T_n(a)=F_a^{\circ n}(1)
$$

Die Höhe ist eine Iterationszahl. Eine nachgelagerte Potenz ist keine zusätzliche Tetrationsstufe:

$$
(T_n(a))^x\ne F_a^{\circ n}(x)
$$

im Allgemeinen.

| Höhe | Basis Zwei |
|---|---|
| $1$ | $2$ |
| $2$ | $4$ |
| $3$ | $16$ |
| $4$ | $65536$ |
| $5$ | $2^{65536}$ |

Die letzte Zahl besitzt 65537 Binärstellen und 19729 Dezimalstellen. Für positive Höhen ist der Binärexponent jeweils der vorherige Turmwert.

## 3. Gemeinsame Fixpunkte

$$
a^p=p\quad\Longleftrightarrow\quad a=p^{1/p}
$$

Jeder Fixpunkt bleibt unter allen ganzzahligen positiven Iterationen erhalten.

$$
F_a'(p)=p\ln a=\ln p
$$

Die Funktion $p^{1/p}$ besitzt ihr Maximum bei $p=e$:

$$
\boxed{a_{\mathrm{krit}}=e^{1/e}}
$$

| Basis | Positive Fixpunkte |
|---|---|
| $a>e^{1/e}$ | keine |
| $a=e^{1/e}$ | $e$ |
| $1<a<e^{1/e}$ | zwei |
| $a=1$ | $1$ |
| $0<a<1$ | einer |

Am kritischen Punkt berührt die Exponentialfunktion die Identitätsgerade mit Steigung Eins. Ihre Umkehrfunktion besitzt dort ebenfalls Steigung Eins, aber entgegengesetzte zweite Ableitung.

### Basis Wurzel Zwei

$$
(\sqrt2)^2=2,\qquad(\sqrt2)^4=4
$$

$$
F_{\sqrt2}'(2)=\ln2,\qquad F_{\sqrt2}'(4)=2\ln2
$$

Zwei ist anziehend, Vier abstoßend. Positive Startwerte unter Vier konvergieren gegen Zwei, oberhalb Vier wachsen die Iterationen unbegrenzt.

Für zwei Fixpunkte mit Verhältnis $r>1$ folgt allgemein

$$
p=r^{1/(r-1)},\qquad q=rp,\qquad a=p^{1/p}.
$$

Im Grenzfall $r\to1$ fallen beide Fixpunkte bei $e$ zusammen.

### Fallende Exponentialfunktion

$$
F_{1/e}(x)=e^{-x},\qquad F_{1/e}(\Omega)=\Omega
$$

$$
\Omega e^\Omega=1
$$

Bei der Basis $e^{-e}$ liegt der Fixpunkt bei $1/e$ und hat Steigung minus Eins. Der gewöhnliche unendliche Potenzturm konvergiert genau für positive Basen im Intervall

$$
e^{-e}\leq a\leq e^{1/e}.
$$

Unterhalb der unteren Grenze entsteht eine alternierende Grenzstruktur mit zwei verschiedenen Werten.

## 4. Parität bei kleinen Basen

Für jede feste positive ganzzahlige Höhe gilt

$$
\lim_{a\to0^+}T_n(a)=
\begin{cases}
0 & n\text{ ungerade}\\
1 & n\text{ gerade}
\end{cases}
$$

Damit trennen sich auch die effektiven Basen der nachgelagerten Potenzen $(T_n(a))^x$ in zwei Familien.

Die zweite Höhe $a^a$ besitzt ein Minimum bei $a=1/e$. Die Rückwendung gerader Höhen ist eine beobachtete Formstruktur, nicht automatisch eine dynamische Bifurkation.

## 5. Beliebige Ausgangsfunktionen

$$
G_n(x)=F_a^{\circ n}(g(x))
$$

Gemeinsame Schnittpunkte aller Kurven einschließlich $G_0$ entstehen an Urbildern der Fixpunkte:

$$
g(x)=p,\qquad F_a(p)=p.
$$

Beispiele für $a=1/e$:

| Ausgangsfunktion | Urbild von $\Omega$ |
|---|---|
| $x$ | $\Omega$ |
| $x^2$ | $\pm\sqrt\Omega$ |
| $\ln x$ | $e^\Omega=1/\Omega$ |
| $e^{-x^2}$ | $\pm\sqrt\Omega$ |

An einer Nullstelle der Ausgangsfunktion entsteht die Folge

$$
0,\ 1,\ a,\ a^a,\ a^{a^a},\ldots
$$

Nach der ersten Exponentiation sind alle reellen Funktionswerte positiv. Bei passender logarithmischer Ausgangsfunktion hebt die erste Iteration den Logarithmus auf:

$$
a^{\log_a x}=x\qquad(a>0,\ a\ne1,\ x>0).
$$

## 6. Gebrochene Iteration

Gesucht ist eine funktionale Quadratwurzel:

$$
H\circ H=F_a.
$$

Eine echte Iterationsfamilie soll, auf geeigneten Bereichen, erfüllen:

$$
F_a^{\circ(s+t)}=F_a^{\circ s}\circ F_a^{\circ t},
\qquad F_a^{\circ0}=\mathrm{id}.
$$

Negative Iteration entspricht der Umkehrfunktion, soweit definiert. Eine gewöhnliche numerische Wurzel oder arithmetische Interpolation genügt nicht.

Falls eine steigende differenzierbare Quadratwurzel einen Fixpunkt $p$ erhält, gilt

$$
H'(p)=\sqrt{F_a'(p)}.
$$

Für die Basis Wurzel Zwei sind die geforderten Steigungen daher

$$
H'(2)=\sqrt{\ln2},\qquad H'(4)=\sqrt{2\ln2}.
$$

Diese lokalen Bedingungen beweisen noch keine globale Existenz oder Eindeutigkeit. Eine stetige reelle Quadratwurzel einer streng fallenden Selbstabbildung eines Intervalls ist unmöglich: Eine solche Wurzel müsste injektiv und monoton sein, ihre doppelte Verkettung wäre steigend.

### Bekannte Lösungsrichtungen

Abel-Koordinate:

$$
A(F(x))=A(x)+1,\qquad F^{\circ t}(x)=A^{-1}(A(x)+t).
$$

Schröder-Koordinate:

$$
B(F(x))=\lambda B(x),\qquad F^{\circ t}(x)=B^{-1}(\lambda^t B(x)).
$$

Beide benötigen geeignete Bereiche und zusätzliche Voraussetzungen. Eine endliche Abel-Koordinate kann einen Fixpunkt nicht enthalten.

Ein explizites Beispiel auf $x>1$:

$$
F(x)=x^2,\qquad F^{\circ t}(x)=x^{2^t}.
$$

## 7. Offene Untersuchungen

- Gebrochene Iteration für die Basis Wurzel Zwei konstruieren und an beiden Fixpunkten prüfen.
- Kritische Basis und langsame Konvergenz genauer untersuchen.
- Paritätsstruktur der geklammerten Potenztürme weiter herleiten.
- Selbsttetration mit variabler Basis und Höhe erst nach Wahl einer kontinuierlichen Iteration definieren.

Verwandt: [Operatoren](OPERATORS.md), [Konstanten](CONSTANTS.md).
