# p-Normen und Einheitsfiguren

*Strukturelle Untersuchung · Arbeitsfassung · 2026-12-13*

**Leitfrage:** Wie verändert ein einziger Exponent die Geometrie, und welche Beziehungen bleiben dabei erhalten?

## 1. Grundstruktur

Für einen reellen Vektor und einen positiven Exponenten:

$$
\|\mathbf x\|_p=\left(\sum_{k=1}^n |x_k|^p\right)^{1/p}
$$

Für $p\geq1$ ist dies eine Norm; für $0<p<1$ eine Quasinorm, da die gewöhnliche Dreiecksungleichung nicht allgemein gilt.

$$
\|\mathbf x\|_\infty=\max_k |x_k|
$$

Die zweidimensionale Einheitsfigur mit Radiusparameter $r>0$ wird durch

$$
|x|^p+|y|^p=r^p
$$

beschrieben. Der Parameter ist der Achsenabschnitt, nicht bei jeder Figur der euklidische Inkreisradius.

| Exponent | Figur | Fläche |
|---|---|---|
| $p\to0^+$ | Kreuz als Grenzmenge | $0$ |
| $p=\frac12$ | konkave Sternfigur | $\frac23r^2$ |
| $p=1$ | Raute | $2r^2$ |
| $p=2$ | Kreis | $\pi r^2$ |
| $p\to\infty$ | Quadrat | $4r^2$ |

Alle Figuren besitzen dieselben vier Achsenpunkte $(\pm r,0)$ und $(0,\pm r)$. Nur der Kreis besitzt kontinuierliche euklidische Rotationssymmetrie; die übrigen regulären Figuren dieser Familie besitzen vierzählige Rotationssymmetrie und Spiegelachsen.

## 2. Fläche und Umfang

Im ersten Quadranten:

$$
y=(r^p-x^p)^{1/p}
$$

Die Gesamtfläche lautet

$$
A_p(r)=4r^2\int_0^1(1-t^p)^{1/p}\,dt
$$

Äquivalent über die Gammafunktion:

$$
A_p(r)=4r^2\frac{\Gamma(1+1/p)^2}{\Gamma(1+2/p)}
$$

| Figur | Fläche bei $r=\frac12$ | Euklidischer Umfang |
|---|---|---|
| Raute | $\frac12$ | $4\sqrt2r$ |
| Kreis | $\frac\pi4$ | $2\pi r$ |
| Quadrat | $1$ | $8r$ |

Die Raute besitzt genau die halbe Fläche des äußeren Quadrats. Die Flächen wachsen monoton mit dem Exponenten.

Der Umfang ist bei der Raute minimal: In jedem Quadranten ist die gerade Verbindung der Achsenpunkte die kürzeste Kurve. Für den Exponenten gegen Null und gegen Unendlich strebt der Umfang jeweils gegen $8r$. Das Grenzkreuz selbst besitzt dagegen nur die geometrische Gesamtlänge $4r$; die Grenzkurve läuft seine Arme doppelt ab.

Für den Exponenten ein Halb lässt sich ein Quadrantenbogen parametrisieren:

$$
x=rt^2,\qquad y=r(1-t)^2,\qquad 0\leq t\leq1
$$

$$
U_{1/2}(r)=4r\left(1+\frac{\ln(1+\sqrt2)}{\sqrt2}\right)
$$

Dieser Umfang ist nicht exakt der Kreisumfang.

## 3. Skalierung und Ableitung

Alle Flächen besitzen dieselbe quadratische Skalierungsstruktur:

$$
A_p(r)=C_p r^2,\qquad A_p'(r)=2C_p r
$$

$$
\boxed{\frac{A_p(r)}{A_p'(r)}=\frac r2}
$$

Beim Kreis und beim äußeren Quadrat entspricht die Ableitung dem euklidischen Umfang:

$$
\begin{aligned}
A_2'(r)&=2\pi r\\
A_\infty'(r)&=8r
\end{aligned}
$$

Bei der Raute dagegen:

$$
A_1'(r)=4r,\qquad U_1(r)=4\sqrt2r
$$

Der Unterschied entsteht, weil sich ihre Seiten bei einer Änderung des Achsenradius nur mit dem Faktor $1/\sqrt2$ in Normalenrichtung verschieben. Mit dem Inkreisradius als Parameter erhält man auch dort den Umfang als Flächenableitung.

Verwandte Dimensionsbeziehung für die Kugel:

$$
V(r)=\frac43\pi r^3,\qquad V'(r)=4\pi r^2
$$

Die Integration der Kreisfläche allein ergibt dagegen das Volumen eines Kegels mit Höhe gleich Grundkreisradius:

$$
\int_0^r\pi t^2\,dt=\frac{\pi r^3}{3}
$$

## 4. Exakte Spiegelung des Kreisbogens

Arbeitsmodell: Den äußeren Kreisbogen im ersten Quadranten an der Rautenseite spiegeln.

$$
x+y=r
$$

Der ursprüngliche und der gespiegelte Bogen erfüllen jeweils

$$
\begin{aligned}
x^2+y^2&=r^2\\
(r-x)^2+(r-y)^2&=r^2
\end{aligned}
$$

mit $0\leq x,y\leq r$.

Die Spiegelung erhält die Bogenlänge. Die vier gespiegelten Bögen bilden eine konkave Figur mit

$$
\boxed{A_{\mathrm{Spiegel}}=(4-\pi)r^2}
$$

$$
U_{\mathrm{Spiegel}}=2\pi r
$$

Die Flächendifferenz zwischen Kreis und Raute wird auf der anderen Seite der Raute abgetragen:

$$
\pi r^2-2r^2=2r^2-(4-\pi)r^2
$$

Bei $r=\frac12$ ergibt sich

$$
A_{\mathrm{Spiegel}}=1-\frac\pi4\approx0{,}214602
$$

Die gespiegelte Figur ist nicht die gewöhnliche Quasinormfigur mit Exponent ein Halb. Sie ist eine eigene geometrische Konstruktion.

## 5. Diagonale als kompakte Koordinate

Auf der Diagonalen gilt

$$
x=y=rt(p),\qquad t(p)=2^{-1/p}
$$

Die normierte Diagonalkoordinate wächst von Null bis Eins:

| Exponent | $t(p)$ |
|---|---|
| $0^+$ | $0$ (Grenzwert) |
| $\frac12$ | $\frac14$ |
| $1$ | $\frac12$ |
| $2$ | $\frac1{\sqrt2}$ |
| $\infty$ | $1$ (Grenzwert) |

Der Abstand des Diagonalpunkts vom Ursprung beträgt $\sqrt2rt(p)$.

Die Spiegelung an der Rautenseite entspricht auf der Diagonalen der einfachen Transformation

$$
t\longmapsto1-t
$$

Im Exponentenraum entsteht daraus die Involution

$$
\boxed{q(p)=\frac{-\ln2}{\ln(1-2^{-1/p})}}
$$

$$
q(q(p))=p,\qquad q(1)=1
$$

Die Grenzwerte Null und Unendlich werden vertauscht. Diese Dualität ist nicht die gewöhnliche Kehrwertbildung des Exponenten.

Für den Kreis ergibt sich

$$
q(2)=\frac{-\ln2}{\ln(1-1/\sqrt2)}\approx0{,}56448
$$

Dieser Exponent stimmt nur am Diagonalpunkt mit dem gespiegelten Kreis überein. Flächen- und Umfangsgleichheit folgen daraus nicht.

## 6. Numerische Beobachtungen und Grenzen

Der Diagonal-Spiegelexponent liegt nahe bei

$$
\frac1{\sqrt\pi}\approx0{,}56419
$$

und bei der Omega-Konstanten

$$
\Omega e^\Omega=1,\qquad \Omega\approx0{,}56714
$$

Es handelt sich um numerische Nähen, nicht um nachgewiesene Identitäten. Insbesondere gilt

$$
q(2)^2\ne\frac1\pi
$$

Eine andere, rein parametrische Symmetrie entsteht durch

$$
s(p)=\frac p{1+p},\qquad s(p)+s(1/p)=1
$$

oder durch die logarithmische Koordinate $\log_2 p$. Diese macht die reziproken Exponenten symmetrisch, nicht aber automatisch die Figuren.

Für die geometrische Diagonalspiegelung eignet sich stattdessen

$$
L(p)=\log_2\left(\frac{t(p)}{1-t(p)}\right)
$$

$$
L(q(p))=-L(p),\qquad L(1)=0
$$

## 7. Hyperbolische Gegenstruktur

Eine verwandte, aber nicht normbildende Kurvenfamilie ist

$$
|x|^p-|y|^p=1
$$

Im ersten Quadranten ergibt der Exponent Eins eine Gerade, der Exponent Zwei eine Hyperbel. Für den Exponenten ein Halb entsteht

$$
x=(1+\sqrt y)^2
$$

Die Differenzstruktur ist von der geschlossenen Summenstruktur der Einheitsfiguren zu unterscheiden.

## 8. Offene Untersuchungen

- Exponenten für gleiche Fläche, gleichen Umfang und gleichen Diagonalpunkt des gespiegelten Kreises getrennt bestimmen.
- Exakte geometrische Spiegelungsfamilie aus den Figuren oberhalb der Raute konstruieren und mit gewöhnlichen Quasinormen vergleichen.
- Umfang als Funktion des Exponenten weiter untersuchen.
- Dimensionsübergreifende Flächen- und Volumenskalierung prüfen.
- Zusammenhang zwischen Normen, orthogonaler Addition und verallgemeinerten Summen ausarbeiten.
- Anwendungen der Quasinormen bei sparsamen Darstellungen untersuchen.

Die Formeln zur Norm, Fläche und Spiegelung sind bekannte oder direkt herleitbare Beziehungen. Die gemeinsame strukturelle Betrachtung ist unser Arbeitsmodell; numerische Ähnlichkeiten bleiben ausdrücklich Beobachtungen.

Verwandtes Thema: [Operatoren](OPERATORS.md), insbesondere Richtungen, Orthogonalität und quadratische Formen.

## 9. Vorzeichen, Skalierung und offene Kurven (2026-12-14)

$$
|x|^p+B|y|^p=1,\qquad p>0
$$

Für $B>0$ entsteht eine geschlossene Figur, für $B=0$ die beiden Geraden $x=\pm1$, für $B<0$ eine offene Figur. Die Achsenpunkte $(\pm1,0)$ bleiben fest. Die vertikale Skalierung gegenüber $|B|=1$ ist $|B|^{-1/p}$.

Für $B=-1$ und $x>1$ gilt

$$
y=(x^p-1)^{1/p},\qquad y''=(1-p)x^{p-2}(x^p-1)^{1/p-2}
$$

Die Krümmungsrichtung wechselt bei $p=1$. Für $p>1$ geht der Abstand zur Diagonalen gegen Null, für $p<1$ wächst er sublinear; die Steigung strebt jeweils gegen Eins. Bei $p=1/2$ gilt $y=x-2\sqrt x+1$. Für festes $x>1$ und $p\to\infty$ gilt $y\to x$; im Kurvengrenzwert kommt bei $x=1$ das vertikale Segment bis $y=1$ hinzu.

Die Grenzwerte der Skalierung für $p\to\infty$ und $|B|\to\infty$ vertauschen nicht: erst $p\to\infty$ liefert Eins, erst $|B|\to\infty$ liefert Null. Bei $B=-1$ vertauscht ein Wechsel der rechten Seite von Eins zu minus Eins die Koordinatenrollen (auch als Vierteldrehung darstellbar). Bei positivem $B$ ist die negative rechte Seite unmöglich.

Negative Exponenten erfordern ausgeschlossene Nullkoordinaten. Die Kehrwertabbildung $(x,y)\mapsto(1/x,1/y)$ überführt negative in positive Exponenten. Ohne Beträge unterscheiden sich gerade und ungerade ganzzahlige Exponenten. Beispiel:

$$
\frac1x+\frac1y=1\quad\Longrightarrow\quad y=1+\frac1{x-1}
$$

Dies ist keine Norm. Hölder-Dualität $1/p+1/q=1$ für $p\ge1$ ist von der Diagonalspiegelung zu unterscheiden. Sie vertauscht Eins und Unendlich und fixiert Zwei.

Siehe [Zahlensysteme](NUMBER_SYSTEMS.md) für quadratische Formen und [Analysis](ANALYSIS.md) für Gamma-Integrale.
