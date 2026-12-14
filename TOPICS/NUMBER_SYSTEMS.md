# Zahlensysteme und Zahlenstruktur

*Strukturelle Untersuchung · Arbeitsfassung*

## 1. Zahl und Darstellung

Eine Zahl ist nicht mit ihrer Ziffernfolge identisch. Im Stellenwertsystem mit ganzzahliger Basis $b\geq2$ gilt

$$
N=\sum_{k=0}^m d_k b^k,\qquad 0\leq d_k<b.
$$

Die Ziffernfolge $10$ bezeichnet jeweils die Basis. Rundheit ist daher teilweise eine Eigenschaft der Darstellung. Exakte Brüche, Wurzeln und symbolische Konstanten vermeiden eine willkürliche Dezimalapproximation.

Der Successor erzeugt die natürlichen Zahlen unabhängig von einer Stellenwertdarstellung:

$$
S(n)=n+1,\qquad S^{\circ n}(0)=n.
$$

## 2. Binärstruktur

$$
600=2^9+2^6+2^4+2^3=(1001011000)_2
$$

Zwei Zustände pro Stelle ergeben bei $n$ Stellen genau $2^n$ mögliche Muster. Fünf Finger mit zwei Zuständen erlauben 32 Muster, zehn Finger 1024. Bei drei unterscheidbaren Zuständen ergeben sich entsprechend $3^5$ und $3^{10}$ Muster.

Digital bedeutet diskret, nicht zwingend binär.

### Ungeordnete Potenzsummen

Arbeitsmodell: Eine natürliche Zahl als Multimenge von Zweierpotenzen darstellen. Addition vereinigt die Multimengen; Überträge können aufgeschoben werden.

$$
2^k+2^k=2^{k+1}
$$

Erst die Normalisierung erzeugt eine eindeutige gewöhnliche Binärdarstellung. Die Rechenarbeit verschwindet nicht, sondern wird zeitlich getrennt. Dies ist strukturell mit redundanten Darstellungen und Carry-save-Verfahren verwandt.

## 3. Verdoppelungsgrad

Jede positive natürliche Zahl besitzt eine eindeutige Zerlegung

$$
\boxed{n=2^k m,\qquad m\text{ ungerade}}
$$

Der Arbeitsbegriff **Verdoppelungsgrad** bezeichnet die bekannte zweieradische Bewertung:

$$
k=v_2(n)=\max\{j\geq0:2^j\mid n\}.
$$

$$
v_2(ab)=v_2(a)+v_2(b)
$$

Beispiel:

$$
120=2^3\cdot15,\qquad v_2(120)=3.
$$

Im Binärsystem ist der Verdoppelungsgrad genau die Anzahl der abschließenden Nullstellen. Für ungerade Zahlen ist er Null. Die Zahl Null selbst besitzt keinen endlichen Verdoppelungsgrad.

Die Zwei wird im Arbeitsmodell als **Verdoppler** ausgezeichnet. Das ändert nicht ihre standardmathematische Eigenschaft als Primzahl. Eins bleibt die multiplikative Einheit und keine Primzahl im üblichen Sinn.

## 4. Harmonisches Zahlenmodell

Arbeitsmodell: Eins ist die Grundfrequenz, jede positive natürliche Zahl ein ganzzahliges Vielfaches davon.

$$
f_n=n f_1,\qquad T_n=\frac{1}{nf_1}
$$

Die Verdoppelung erzeugt Oktavfamilien:

$$
m,\ 2m,\ 4m,\ 8m,\ldots
$$

Der ungerade Kern kennzeichnet die Familie, der Verdoppelungsgrad die Oktavlage. Primzahlen größer Eins besitzen keine Zerlegung in kleinere ganzzahlige Frequenzmultiplikatoren größer Eins.

Die Frequenzaddition ist nicht mit der physikalischen Überlagerung zweier Schwingungen gleichzusetzen. Fourier-Moden verschiedener ganzzahliger Frequenzen sind über eine Grundperiode orthogonal.

## 5. Parität und komplexe Richtungen

$$
e^{ix}=\cos x+i\sin x
$$

In der Potenzreihe liegen gerade Potenzen auf der reellen, ungerade auf der imaginären Achse:

$$
i^{2k}=(-1)^k,\qquad i^{2k+1}=i(-1)^k.
$$

Kosinus ist gerade, Sinus ungerade. Komplexe Konjugation erhält den geraden Anteil und kehrt den imaginären Anteil um. Das motiviert die Untersuchung von Parität als Richtungsstruktur, beweist aber keine allgemeine geometrische Orthogonalität gerader und ungerader natürlicher Zahlen.

## 6. Vergleich von Basen

| Basis | Primfaktorzerlegung |
|---|---|
| $2$ | $2$ |
| $10$ | $2\cdot5$ |
| $12$ | $2^2\cdot3$ |
| $60$ | $2^2\cdot3\cdot5$ |

Ein vollständig gekürzter Bruch besitzt genau dann eine endliche Darstellung in ganzzahliger Basis, wenn sein Nenner eine Potenz der Basis teilt.

Die Basis Wurzel Zwei erzeugt eine Zwischenstufe der binären Potenzskala:

$$
(\sqrt2)^k=2^{k/2}
$$

$$
1,\sqrt2,2,2\sqrt2,4,4\sqrt2,8,\ldots
$$

Jede zweite Stelle entspricht einer gewöhnlichen Zweierpotenz. Dies ist zunächst eine Gewichtsskala, noch kein Nachweis eines eindeutigen Stellenwertsystems mit festem Ziffernalphabet.

Weitere untersuchte Gewichtsskalen: Fakultäten und Selbstpotenzen $k^k$. Für letztere fehlen bislang eindeutige Ziffern- und Normalisierungsregeln.

## 7. Offene Untersuchungen

- Ungerade Kerne und ihre multiplikativen Beziehungen untersuchen.
- Harmonisches Modell von tatsächlichen Fourier- und Frequenzoperationen sauber trennen.
- Redundante Binärdarstellungen und Normalisierung formal vergleichen.
- Nichtganzzahlige Basen und alternative Gewichtsskalen auf Eindeutigkeit prüfen.

Verwandt: [Operatoren](OPERATORS.md), [Potenzterme](POWERS.md).

## 8. Verallgemeinerte imaginäre Einheit (2026-12-14)

$$
A_k=\mathbb R[j]/(j^2-k),\qquad z=a+jb
$$

$$
(a+jb)(c+jd)=(ac+kbd)+j(ad+bc)
$$

$$
\bar z=a-jb,\qquad N(z)=z\bar z=a^2-kb^2,\qquad N(zw)=N(z)N(w)
$$

| Parameter | Algebra | Geometrischer Typ |
|---|---|---|
| $k<0$ | komplexe Zahlen nach Skalierung | elliptisch |
| $k=0$ | Dualzahlen | parabolisch |
| $k>0$ | split-komplexe Zahlen nach Skalierung | hyperbolisch |

Alle sind kommutative assoziative reelle Algebren der Dimension Zwei. Ein Element ist genau dann invertierbar, wenn $N(z)\ne0$; dann $z^{-1}=\bar z/N(z)$. Für $k=0$ ist $\varepsilon^2=0$ bei $\varepsilon\ne0$. Für $k=1$ sind $(1+j)(1-j)=0$ und $(1\pm j)/2$ orthogonale Idempotente; die Algebra ist isomorph zu $\mathbb R\times\mathbb R$. Nur der komplexe Typ ist ein Körper.

$$
e^{jt}=C_k(t)+jS_k(t)
$$

$$
C_k(t)=\sum_{n=0}^\infty\frac{k^nt^{2n}}{(2n)!},\qquad
S_k(t)=\sum_{n=0}^\infty\frac{k^nt^{2n+1}}{(2n+1)!}
$$

$$
C_k^2-kS_k^2=1,\qquad S_k'=C_k,\qquad C_k'=kS_k
$$

Für $k=-1,0,1$ ergeben sich die Paare $(\cos,\sin)$, $(1,t)$ und $(\cosh,\sinh)$. Die Einheitsgruppen entsprechen Drehung, Scherung und hyperbolischer Drehung; die Exponentialabbildung erreicht beim dualen und hyperbolischen Typ nur die Identitätskomponente.

## 9. Gemeinsame rationale Darstellung

$$
\frac{1+jt}{1-jt}=\frac{1+kt^2}{1-kt^2}+j\frac{2t}{1-kt^2}
$$

$$
r_k^2-ks_k^2=1,\qquad a\oplus_k b=\frac{a+b}{1+kab}
$$

Die Bruchdarstellung gilt, wenn die Nenner invertierbar sind. Für $k>0$ sind $t=\pm1/\sqrt k$ ausgeschlossen. Für $k=0$ entsteht die Gerade $r=1,s=2t$; für $k<0$ die geschlossene elliptische Einheitsfigur nach Ergänzung des fehlenden Punktes. Die hyperbolische Einheitsfigur ist nicht mit dem gekrümmten hyperbolischen Raum gleichzusetzen.

## 10. Matrixdarstellung und nächster Anschluss

$$
J_k=\begin{pmatrix}0&k\\1&0\end{pmatrix},\qquad J_k^2=kI
$$

$$
M(a+jb)=aI+bJ_k,\qquad \det M=N(z)
$$

Dies ist eine injektive Algebra-Darstellung. Die Multiplikation durch $e^{jt}$ wird durch $e^{tJ_k}$ realisiert. Als nächstes die Eigenwerte, Jordanform, Generatoren und Erhaltungsformen dieser Matrizen systematisch herleiten.

Dualzahlen transportieren Ableitungen: $f(x+\varepsilon)=f(x)+\varepsilon f'(x)$ für analytische Funktionen bzw. geeignete duale Erweiterungen. Beispiel $(2+\varepsilon)^3=8+12\varepsilon$. Abgeschnittene Polynomringe mit $\varepsilon^{m+1}=0$ transportieren Taylor-Koeffizienten bis zur Ordnung $m$; Anschluss an automatische Differentiation und Jets.

Weitere Wege: Quaternionen, Clifford-Algebren, projektive Geometrie, Gruppen­kontraktionen. Elliptische Kurven $y^2=x^3+ax+b$ sind keine Ellipsen; nichtsinguläre komplexe elliptische Kurven sind komplexe Tori mit Gruppenstruktur. Kryptographische Kurven über endlichen Körpern sind davon als eigener Anwendungsbereich zu unterscheiden.

Siehe [Rationale Trigonometrie](RATIONAL_TRIGONOMETRY.md), [Symmetrien und Gruppen](SYMMETRY_GROUPS.md), [Analysis](ANALYSIS.md).
