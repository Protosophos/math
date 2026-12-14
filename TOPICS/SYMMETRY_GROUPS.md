# Symmetrien, Invarianten und Lie-Gruppen

*Arbeitsfassung · 2026-12-14*

## Parität als eigenständige Strukturinformation

$$
Tf(x)=f(-x),\qquad T^2=I
$$

$$
f_+=\frac{f+Tf}{2},\qquad f_-=\frac{f-Tf}{2}
$$

Die Eigenräume zu $+1,-1$ sind gerade und ungerade Funktionen. Auf einem symmetrischen Definitionsbereich ist die Zerlegung eindeutig. Multiplikation addiert die Paritätsbits modulo Zwei (XOR); die Ableitung wechselt die Klasse, die zweite Ableitung erhält sie. Die Nullfunktion gehört zu beiden Klassen.

$$
s(t)=\frac{2t}{1+t^2},\qquad s(t)^2=\frac{4t^2}{(1+t^2)^2}
$$

Das Quadrieren entfernt den Vorzeichenwechsel einer ungeraden Funktion und verliert Vorzeicheninformation. Summe gleichartiger Paritäten erhält die Klasse; gemischte Summen im Allgemeinen nicht. Quotienten folgen derselben Paritätsregel wie Produkte auf ihrem Definitionsbereich. Dies ist eine $\mathbb Z_2$-Graduierung der Funktionenalgebra.

## Unitarität und Hilbert-Räume

Ein unitärer Operator ist linear, surjektiv und erhält das Skalarprodukt:

$$
\langle Uf,Ug\rangle=\langle f,g\rangle,\qquad U^*U=UU^*=I
$$

Die unitär normierte Fouriertransformation ist ein Beispiel. Eine Skalierung durch $a\in\mathbb C$ ist genau dann unitär, wenn $|a|=1$. Addition einer festen Nichtnullfunktion ist zwar eine Translation, aber nicht linear.

| Gruppe | Grundraum | Reelle Dimension der Gruppe |
|---|---|---|
| $O(1)$ | $\mathbb R$ | $0$ |
| $SO(2)$ | $\mathbb R^2$ | $1$ |
| $U(1)$ | $\mathbb C$ | $1$ |
| $U(2)$ | $\mathbb C^2$ | $4$ |
| $SU(2)$ | $\mathbb C^2$ | $3$ |
| $O(4)$ | $\mathbb R^4$ | $6$ |

$$
O(n)=\{R:R^TR=I\},\qquad U(n)=\{U:U^*U=I\}
$$

Die speziellen Gruppen haben zusätzlich Determinante Eins. $U(2)$ erhält neben der reellen Metrik die komplexe Struktur.

## Zweikanalsystem und Qubit

$$
U=\frac1{\sqrt2}\begin{pmatrix}1&1\\-1&1\end{pmatrix}\in SU(2)
$$

Die Eingabe $(1,0)^T$ wird auf $(1,-1)^T/\sqrt2$ abgebildet; die Summe der Betragsquadrate bleibt Eins. Anwendung: idealisierte verlustfreie optische Kanalmischung oder Qubit-Gate.

$$
U=e^{i\phi}S,\qquad S\in SU(2)
$$

Die Zerlegung ist bis zum gemeinsamen Vorzeichenwechsel eindeutig. $U(2)$ ist daher nicht einfach das direkte Produkt, sondern $(U(1)\times SU(2))/\mathbb Z_2$. Globale Phase eines isolierten Qubits ist nicht direkt beobachtbar; relative Phasen sind relevant. $SU(2)$ überlagert $SO(3)$ zweifach und wirkt auf der Bloch-Kugel.

## Generatoren

$$
\sigma_x=\begin{pmatrix}0&1\\1&0\end{pmatrix},\quad
\sigma_y=\begin{pmatrix}0&-i\\i&0\end{pmatrix},\quad
\sigma_z=\begin{pmatrix}1&0\\0&-1\end{pmatrix}
$$

$$
H=aI+b\sigma_x+c\sigma_y+d\sigma_z,\qquad U(t)=e^{-itH}
$$

Für reelle Koeffizienten ist $H$ hermitesch. Bei $a=0$ ist die Entwicklung speziell unitär. Allgemein gilt

$$
\det(e^A)=e^{\mathrm{tr}(A)}
$$

Die Spur des Generators steuert die Determinante der Exponentialtransformation.

## Cayley-Transformation

$$
U=(I+iH)(I-iH)^{-1}
$$

Für hermitesches $H$ ist $U$ unitär. Erfasst werden genau unitäre Matrizen ohne Eigenwert $-1$. Bei spurfreien hermiteschen Zwei-mal-zwei-Matrizen liegen die Eigenwerte von $H$ entgegengesetzt, daher ist $\det U=1$. Für höhere Dimensionen folgt dies aus Spurfreiheit allein nicht.

## Offene Anschlüsse

Lie-Algebra, Kommutator, Quaternionen, Spinoren, Clifford-Algebren; Matrixdarstellung der drei zweidimensionalen Algebren als nächster Schritt. Siehe [Zahlensysteme](NUMBER_SYSTEMS.md), [Rationale Trigonometrie](RATIONAL_TRIGONOMETRY.md), [Analysis](ANALYSIS.md).
