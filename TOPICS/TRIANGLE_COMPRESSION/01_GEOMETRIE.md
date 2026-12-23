# 01 – Geometrie der Kompressionsdreiecke

## 1. Preis und Hüllkurve

Sei $`p(t)`$ eine beobachtete reelle Preisgröße auf einer einheitlichen Zeitachse. Eine Preisdefinition (Midquote, Trade oder logarithmierter Preis) wird je Experiment vorab festgelegt. Die Hüllkurve ist eine geschätzte lokale Struktur und nicht zwingend eine harte Begrenzung aller Beobachtungen.

Setze den Zeitursprung auf den linken Rand $`t_{0}`$ und $`\tau=t-t_{0}`$.

```math
U(\tau)=u_{0}+a_{u}\tau,\qquad L(\tau)=l_{0}+a_{l}\tau,\qquad u_{0}>l_{0}
```

Auf dem betrachteten Intervall muss $`U>L`$ gelten. $`U`$ ist obere, $`L`$ untere Grenze.

## 2. Symmetrischer Koordinatenwechsel

```math
M=\frac{U+L}{2},\qquad A=\frac{U-L}{2},\qquad W=2A
```

```math
M(\tau)=M_{0}+m\tau,\qquad A(\tau)=A_{0}+c\tau
```

```math
M_{0}=\frac{u_{0}+l_{0}}{2},\quad A_{0}=\frac{u_{0}-l_{0}}{2},\quad
m=\frac{a_{u}+a_{l}}{2},\quad c=\frac{a_{u}-a_{l}}{2}
```

Die Umkehrung ist eindeutig:

```math
U=M+A,\qquad L=M-A
```

```math
a_{u}=m+c,\qquad a_{l}=m-c
```

Die Differenz liefert zunächst die Breite, nicht die Mittellinie. $`M=L+W/2`$ ist die alternative Darstellung.

Die Mittellinie ist geometrisch äquidistant zu beiden Grenzen in **vertikaler Preisrichtung** zur selben Zeit. Sie ist nicht notwendigerweise eine euklidische Winkelhalbierende, kein Mittelwert der beobachteten Preise und kein Gleichgewichtspreis.

## 3. Drei Grundklassen

| Bedingung | Struktur | Breite |
|---|---|---|
| $`c<0`$ | Konvergenz | nimmt ab |
| $`c=0`$ | paralleler Korridor | konstant |
| $`c>0`$ | Divergenz | nimmt zu |

Kompression bedeutet $`c<0`$ und $`A>0`$. Der Grenzfall $`A=0`$ ist ein Schnittpunkt, kein Korridor. Eine Berührung oder Überschreitung durch den Markt ist keine mathematische notwendige Folge.

## 4. Sieben gerichtete Unterklassen

Für $`c<0`$ definiere die positive Kompressionsgeschwindigkeit $`k=-c`$ und das dimensionslose Verhältnis $`r=m/k`$. Dann:

```math
a_{u}=k(r-1),\qquad a_{l}=k(r+1)
```

| Bereich | obere Steigung | untere Steigung | Mitte |
|---|---|---|---|
| $`r>1`$ | positiv | positiv | aufwärts |
| $`r=1`$ | null | positiv | aufwärts |
| $`0<r<1`$ | negativ | positiv | aufwärts |
| $`r=0`$ | negativ | positiv | horizontal |
| $`-1<r<0`$ | negativ | positiv | abwärts |
| $`r=-1`$ | negativ | null | abwärts |
| $`r<-1`$ | negativ | negativ | abwärts |

Damit bilden steigende Keile, fallende Keile und gegenläufig begrenzte Dreiecke eine gemeinsame Struktur. Der Name „symmetrisch“ bei $`r=0`$ meint Spiegelsymmetrie zur horizontalen Mittellinie in dieser Koordinate. Die Klassifikation ist geometrisch, keine Richtungsprognose.

## 5. Spitze als extrapolierte Größe

```math
T_{*}=\frac{A_{0}}{k},\qquad p_{*}=M_{0}+mT_{*}=M_{0}+rA_{0}
```

Für $`0\le\tau<T_{*}`$ gilt:

```math
A(\tau)=k(T_{*}-\tau),\qquad
T_{\mathrm{rest}}(\tau)=\frac{A(\tau)}{k}=T_{*}-\tau
```

Der Spitzenzeitpunkt $`t_{*}=t_{0}+T_{*}`$ ist eine Eigenschaft der *geschätzten Geraden*. Er ist weder ein garantierter Ausbruchstermin noch eine Prognose des späteren Marktpreises $`p_{*}`$. Ab und nach dem Schnittpunkt darf die ursprüngliche obere/untere Zuordnung nicht fortgeschrieben werden. Bei $`c\to0^{-}`$ kann die Schätzung der Spitze extrem instabil werden; $`c=0`$ hat keine endliche Spitze.

## 6. Normalform

Mit dimensionsloser Zeit und dimensionslosem Preis

```math
x=\frac{\tau}{T_{*}},\qquad y=\frac{p-M_{0}}{A_{0}}
```

ergibt sich die kanonische Darstellung

```math
u(x)=1+(r-1)x,\qquad l(x)=-1+(r+1)x
```

```math
M_{\mathrm{norm}}=rx,\qquad A_{\mathrm{norm}}=1-x,\qquad 0\le x<1
```

Alle nichtdegenerierten linearen Kompressionsdreiecke besitzen unter unabhängiger positiver Zeit- und Preisskalierung diese Normalform mit einem einzigen Formparameter $`r`$. Subtrahiert man zusätzlich die Mittellinie (Scherung im Zeit-Preis-Raum), bleiben die Grenzen $`\pm(1-x)`$ übrig. Damit lässt sich Form von Trend vollständig trennen; die Scherung ist kein realer Marktprozess.

Die Bewegung innerhalb der Hülle lautet

```math
z(t)=\frac{p(t)-M(t)}{A(t)}
```

Für Punkte in der Hülle ist $`-1\le z\le1`$. Außerhalb darf $`z`$ diesen Bereich verlassen. Bei sehr kleinem $`A`$ ist die Normierung numerisch empfindlich; Mindestbreite und Tickgröße beachten. Werte nicht stillschweigend abschneiden.

## 7. Fläche und geometrische Kompression

Für $`0\le b\le T_{*}`$ ist die eingeschlossene Fläche

```math
F(b)=\int_{0}^{b} W(\tau)\,d\tau=2A_{0}b-kb^{2}
```

```math
F(T_{*})=A_{0}T_{*}=\frac{A_{0}^{2}}{k}
```

Ab einer beobachteten Zeit $`\tau`$ bis zur theoretischen Spitze beträgt die Restfläche $`A(\tau)^{2}/k`$. Einheit ist Preis mal Zeit (bei Logpreis nur Zeit). Sie beschreibt geometrischen Bewegungsraum, keine gehandelte Menge oder physikalische Energie.

## 8. Rechenbeispiel (synthetisch)

$`U(\tau)=110-\tau`$, $`L(\tau)=90+3\tau`$. Daraus:

```math
M=100+\tau,\quad A=10-2\tau,\quad k=2,\quad r=0{,}5
```

Spitze bei $`\tau=5`$, $`p_{*}=105`$. Nach $`\tau=2`$ liegen Grenzen bei $`108`$ und $`96`$, Mitte bei $`102`$, Amplitude bei $`6`$. Für $`p=105`$ gilt $`z=0{,}5`$. Die relative verbleibende Breite ist $`0{,}6`$, die Restdauer $`3`$. Gesamtfläche $`50`$; Restfläche $`18`$. Das sind geometrische Identitäten, keine Marktdaten.

## Offene Fragen

- Wie linear sind tatsächlich gemessene Hüllen? Vergleich mit exponentiellen, gekrümmten und stückweise linearen Modellen.
- Welche Mindestauflösung ist nötig, damit Spitze und $`r`$ stabil geschätzt werden?
- Ist die vertikale Mittellinie für Marktbewegungen nützlicher als eine nach Kontaktpunkten oder Liquidität gewichtete Mitte?
