# Operatoren – strukturelle Untersuchung

Stand: 2026-12-13 · Arbeitsfassung

## 1. Fragestellung

Nicht Rechenverfahren, sondern die innere Architektur der Operationen untersuchen: Was wird wiederholt, was bleibt invariant, welche Elemente sind neutral, welche Transformationen verbinden Operationen? Kleine überprüfbare Schritte sollen ein Gesamtbild ergeben.

Status: **Identität** = formal hergeleitet; **Arbeitsmodell** = gewählte Perspektive; **offen** = noch nicht geklärt. Bekannte Identitäten werden nicht als neue mathematische Entdeckungen ausgegeben.

## 2. Successor und Zählen

Auf den natürlichen Zahlen einschließlich Null sei S(n)=n+1. Null ist der Ausgangspunkt, S die Nachfolgerabbildung. Zählen ist wiederholte Anwendung von S. S^n bezeichnet hier n-fache Verkettung, nicht numerische Potenzierung.

$$S^0(a)=a,\qquad S^n(a)=a+n.$$

Die Identität ist die nullfache Anwendung. Der Vorgänger ist auf positiven natürlichen Zahlen definiert; auf den ganzen Zahlen ist er die Umkehrabbildung von S. S hat keinen Fixpunkt auf den ganzen Zahlen.

## 3. Wiederholung als Erzeugungsprinzip

Für natürliche Wiederholungszahlen:

| Operation | Rekursion | Startwert |
|---|---|---|
| Addition | a+(n+1)=S(a+n) | a+0=a |
| Multiplikation | a(n+1)=an+a | a·0=0 |
| Potenzierung | a^(n+1)=a^n·a | a^0=1 (a>0) |
| Tetration | T_(n+1)=a^(T_n) | T_0=1 (a>0) |

Jede Stufe wiederholt eine Abbildung der vorherigen Stufe. Die Reihenfolge ist bei Potenztürmen wesentlich. Erweiterungen auf nichtganzzahlige Wiederholungszahlen sind eigene Probleme.

Selbstverknüpfungen: a+a=2a, a·a=a², a^a=T_2(a). Bei a=2 fallen Addition, Multiplikation, Potenzierung und Tetration der Höhe 2 im Wert 4 zusammen. Das ist eine Identität, keine Gleichheit der Operationen.

## 4. Reihen- und Paralleloperationen

Für positive reelle a,b:

$$P(a,b)=\frac{1}{1/a+1/b}=\frac{ab}{a+b}.$$

Die Paralleldifferenz ist

$$D(a,b)=\frac{1}{1/a-1/b}=\frac{ab}{b-a}.$$

D ist für a≠b definiert, kann negativ werden und bleibt daher nicht stets im positiven Zahlenraum. Auf der Diagonalen ist D nicht definiert; einseitige Grenzwerte haben unterschiedliche Vorzeichen.

| Verknüpfung | Selbstverknüpfung | Neutral (wo definiert) |
|---|---|---|
| Addition | 2a | 0 |
| Subtraktion | 0 | 0 rechts |
| Multiplikation | a² | 1 |
| Division | 1 | 1 rechts |
| Parallelsumme | a/2 | ∞ (Erweiterung) |
| Paralleldifferenz | undefiniert | ∞ rechts (Erweiterung) |

Addition und Parallelsumme sind kommutativ und assoziativ. Auf [0,∞] lassen sie sich stetig mit vertauschten neutralen und absorbierenden Elementen erweitern: Addition neutral 0, absorbierend ∞; Parallelsumme neutral ∞, absorbierend 0. Bei Multiplikation bleibt 0·∞ unbestimmt. Subtraktion und Division sind im Allgemeinen weder kommutativ noch assoziativ.

n gleiche positive Elemente in Reihe ergeben na, parallel a/n (n≥1).

## 5. Dualität und Invarianten

Die Kehrwertabbildung R(a)=1/a ist auf positiven Zahlen eine Involution: R∘R=id. Sie vertauscht in der Erweiterung 0 und ∞; ihr positiver Fixpunkt ist 1, auf den reellen bzw. komplexen Zahlen ohne Null zusätzlich −1.

$$R(a+b)=P(R(a),R(b)),\qquad R(ab)=R(a)R(b).$$

Auch die Differenzen werden durch R ineinander überführt, wo beide Seiten definiert sind. Die Paralleldifferenz hebt die Parallelsumme auf: D(P(a,b),b)=a für positive a,b.

Zentrale Produktidentitäten:

$$(a+b)P(a,b)=ab,$$

$$(a-b)D(a,b)=-ab\quad(a\ne b).$$

Die erste Identität erhält das Produkt beim Übergang vom Paar (a,b) zum Paar (a+b,P(a,b)). Für positive Zahlen bleibt daher auch die Summe der Logarithmen erhalten. Die Transformation ist nicht injektiv auf geordneten Paaren, weil sie a und b nicht unterscheidet.

Multiplikation mit c>0 verteilt sich über beide Summen:

$$c(a+b)=ca+cb,\qquad cP(a,b)=P(ca,cb).$$

Die Parallelsumme ist die Hälfte des harmonischen Mittels. Für arithmetisches Mittel A, harmonisches Mittel H und geometrisches Mittel G gilt AH=G²=ab.

## 6. Geometrie der Operatorflächen

Arbeitsmodell: jede binäre Operation als Fläche z=F(x,y). Schnittkurven markieren gleiche Ergebnisse, nicht automatisch Fixpunkte. Für Addition, Subtraktion und Multiplikation ergeben sich in der xy-Ebene:

- Addition = Subtraktion: y=0.
- Addition = Multiplikation: y=x/(x−1), x≠1.
- Subtraktion = Multiplikation: y=x/(x+1), x≠−1.

Der Diagonalschnitt x=y liefert 2x, 0, x², 1 (x≠0), x^x (x>0), x/2 (x>0). Die Paralleldifferenz ist dort undefiniert. Bei (2,2,4) treffen Addition, Multiplikation und Potenzierung zusammen.

Offen: Welche Ordnungsgebiete und Flächenabstände sind strukturell ausgezeichnet? Ein optisch auffälliger Schnitt allein begründet keine besondere Konstante.

## 7. Verkettung und Fixpunkte

Für Selbstabbildungen f,g eines gemeinsamen Bereichs gilt: Wenn f(p)=g(p)=p, dann fixieren auch f∘g und g∘f den Punkt p. Die Identität ist neutral für Verkettung. Die Selbstabbildungen, die p fixieren, bilden ein Monoid; die bijektiven darunter eine Gruppe. Bei differenzierbaren reellen Funktionen gilt am gemeinsamen Fixpunkt (f∘g)'(p)=f'(p)g'(p).

Beispiel: f(x)=x²−3, g(x)=2x−p mit p=(1+√13)/2. Beide und beide Verkettungen fixieren p. Allgemein ist Verkettung nicht kommutativ.

## 8. Richtungen und quadratische Formen

Für zwei Vektoren mit Beträgen a,b und Winkel θ gilt

$$\|u+v\|^2=a^2+b^2+2ab\cos\theta.$$

Gleichrichtung ergibt a+b, Orthogonalität ergibt √(a²+b²), Gegenrichtung ergibt |a−b|. Reelle Zahlen allein haben keine zwei unabhängigen Richtungen.

Die Parallelsumme ist kein Skalarprodukt. Eine echte Verbindung zu quadratischen Formen ist für a,b>0:

$$P(a,b)=\min_{s+t=1}(as^2+bt^2).$$

Einsetzen von t=1−s und Ableiten liefert s=b/(a+b), t=a/(a+b). Das Minimum ist ab/(a+b).

## 9. Offene Arbeitsschritte

- Wiederholung, Umkehrung und Selbstverknüpfung systematisch unterscheiden.
- Reihen- und Paralleloperationen nach Definitionsbereichen, Neutralität und Dualität klassifizieren.
- Operatorflächen paarweise untersuchen und Ordnungsgebiete bestimmen.
- Prüfen, welche Invarianten bei wiederholter Transformation von Zahlenpaaren erhalten bleiben.
- Orthogonale Addition und Parallelverknüpfung nicht aufgrund sprachlicher Ähnlichkeit gleichsetzen.
- Potenzterme und kontinuierliche Iteration später als eigenes Thema ausarbeiten.

Anschluss an Altbestand: [Operator-Matrix](../OPERATOR_MATRIX.md) behandelt Differential- und Integraloperatoren in einem physikalischen Arbeitsmodell, nicht dieselbe Art binärer Verknüpfung.
