# Rationale Kreisparametrisierung und Trigonometrie

*Arbeitsfassung · 2026-12-14*

## Bildungsgesetz und Invariante

$$
r(t)=\frac{1-t^2}{1+t^2},\qquad s(t)=\frac{2t}{1+t^2}
$$

$$
r(t)^2+s(t)^2=1,\qquad z(t)=r(t)+is(t)=\frac{1+it}{1-it}
$$

Die Cayley-Parametrisierung ist nicht periodisch. Sie durchläuft den Kreis ohne den Punkt $-1$ genau einmal. Beide Enden der reellen Geraden haben denselben Grenzpunkt $-1$. Die Einpunktkompaktifizierung ergänzt diesen Punkt.

$$
z(t)=e^{2i\arctan t},\qquad \alpha'(t)=\frac{2}{1+t^2}
$$

Die Winkelgeschwindigkeit ist nicht konstant. Ihr Integral über die reelle Gerade beträgt $2\pi$.

## Dreiecksrechnung

Für Ankathete $a$, Gegenkathete $b$ und Hypotenuse $c$ eines rechtwinkligen Dreiecks:

$$
t=\frac{b}{c+a},\qquad a=cr(t),\qquad b=cs(t)
$$

Beispiel: $a=3,b=4,c=5$ liefert $t=1/2$. Für allgemeine Dreiecke mit Seiten $a,b,c$ und Winkel $\alpha$ gegenüber $a$ gilt

$$
t_\alpha=\sqrt{\frac{a^2-(b-c)^2}{(b+c)^2-a^2}}
$$

Dies ist die Halbwinkelkoordinate; der gewöhnliche Winkel ist $2\arctan t_\alpha$. Die rationale Trigonometrie nach Wildberger verwendet dagegen Spreizung $\sin^2\alpha$ und Quadranz (quadrierte Länge). Spreizung unterscheidet Ergänzungswinkel nicht.

## Gruppenoperation

$$
a\oplus b=\frac{a+b}{1-ab},\qquad z(a\oplus b)=z(a)z(b)
$$

Neutral ist $0$, invers zu $a$ ist $-a$. Bei $ab=1$ ergibt sich der gemeinsame Unendlichkeitspunkt. Für $a\ne0$ gilt $\infty\oplus a=-1/a$, ferner $\infty\oplus0=\infty$ und $\infty\oplus\infty=0$.

$$
(\mathbb R\cup\{\infty\},\oplus)\cong U(1)\cong SO(2)\cong\mathbb R/(2\pi\mathbb Z)
$$

$$
R(t)=\begin{pmatrix}r(t)&-s(t)\\s(t)&r(t)\end{pmatrix}
$$

## Beobachtungen an Summe und Produkt

$$
r+s=\frac{1+2t-t^2}{1+t^2},\qquad rs=\frac{2t(1-t^2)}{(1+t^2)^2}
$$

Die Summe hat Nullstellen $1\pm\sqrt2$ mit Summe $2$, Produkt $-1$ und Abstand $2\sqrt2$. Das Produkt ist ungerade und hat Nullstellen $-1,0,1$. Die Summe ist keine achsensymmetrische Funktion um $t=1$.

$$
(r+s)^2+(r-s)^2=2
$$

Normierte Summe und Differenz bilden eine orthogonale Transformation (mit Determinante minus Eins in dieser Reihenfolge).

## Anschluss

[Zahlensysteme](NUMBER_SYSTEMS.md), [Symmetrien und Gruppen](SYMMETRY_GROUPS.md), [Analysis](ANALYSIS.md). Offene Richtung: Möbius-Transformationen, projektive Gerade und Doppelverhältnis.
