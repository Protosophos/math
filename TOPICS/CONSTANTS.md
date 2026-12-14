# Ausgezeichnete Konstanten

*Strukturelle Untersuchung · Arbeitsfassung*

**Leitfrage:** Welche Konstanten werden durch eine Operation, Symmetrie, Grenzbildung oder Invariante ausgezeichnet?

## 1. Neutrale Elemente und Grenzen

| Operation | Neutrales Element |
|---|---|
| Addition | $0$ |
| Multiplikation | $1$ |
| Parallelsumme | $\infty$ (erweiterter Bereich) |

$$
R(x)=\frac1x,\qquad R(1)=1
$$

Die Kehrwertbildung vertauscht Null und Unendlich in der erweiterten positiven Zahlengeraden. Die Eins bleibt fest.

## 2. Zwei und Eulerzahl

Die Zwei ist durch Verdoppelung und eine Übereinstimmung mehrerer Selbstverknüpfungen ausgezeichnet:

$$
2+2=2\cdot2=2^2=4.
$$

Die Eulerzahl entsteht als Grenzwert kontinuierlich verfeinerter Verzinsung:

$$
e=\lim_{n\to\infty}\left(1+\frac1n\right)^n.
$$

Der erste Wert dieser Folge ist Zwei. Die Exponentialfunktion zur Basis Eulerzahl ist durch ihre Ableitung ausgezeichnet:

$$
\frac{d}{dx}e^x=e^x.
$$

Die Bezeichnungen diskreter Verdoppler und kontinuierliches Wachstum sind Arbeitsbilder. Die Eulerzahl selbst ist kein Verdoppelungsfaktor pro Zeiteinheit; bei Wachstumsrate Eins beträgt die Verdoppelungszeit $\ln2$.

$$
2^x=e^{x\ln2}
$$

Beide Basen erlauben diskrete wie kontinuierliche Parameter. Auch die komplexe Rotation ist für beide möglich:

$$
2^{it}=e^{it\ln2}=\cos(t\ln2)+i\sin(t\ln2).
$$

## 3. Vier und Pi

Ein Quadrat mit Seitenlänge Eins besitzt Umfang Vier; sein Inkreis mit Durchmesser Eins besitzt Umfang Pi.

$$
U_{\mathrm{Quadrat}}=4,\qquad U_{\mathrm{Kreis}}=\pi.
$$

Die Flächen- und Umfangsverhältnisse stimmen überein:

$$
\frac{A_{\mathrm{Kreis}}}{A_{\mathrm{Quadrat}}}
=\frac{U_{\mathrm{Kreis}}}{U_{\mathrm{Quadrat}}}
=\frac\pi4.
$$

Für ein regelmäßiges umbeschriebenes Polygon mit Inkreisradius ein Halb gilt

$$
U_n=n\tan\left(\frac\pi n\right).
$$

$$
U_4=4,\qquad \lim_{n\to\infty}U_n=\pi.
$$

Die Verfeinerung führt von diskreter Rotationssymmetrie zur kontinuierlichen Kreissymmetrie.

### Strukturelle Analogie

$$
2\longrightarrow e,\qquad 4\longrightarrow\pi
$$

Die erste Grenzfolge wächst, die zweite fällt. Beide besitzen einen Verfeinerungsparameter. Dies ist eine Analogie, keine behauptete Proportion oder gemeinsame dynamische Gesetzmäßigkeit.

## 4. Wurzel Zwei

$$
1^2+1^2=(\sqrt2)^2
$$

Die Wurzel Zwei ist die Diagonale des Einheitsquadrats und das Seitenverhältnis eines Rechtecks, das bei Halbierung entlang der längeren Seite ähnlich bleibt (DIN-Papierformat).

$$
(\sqrt2)^2=2,\qquad(\sqrt2)^4=4.
$$

Sie ist zugleich eine halbe Potenzstufe der Binärskala und eine Tetrationsbasis mit zwei besonders einfachen Fixpunkten.

## 5. Kritische Tetrationsbasis

$$
\tau=e^{1/e}\approx1{,}444667861
$$

Das Symbol Tau ist hier nur ein lokaler Arbeitsname, keine allgemein verbindliche Bezeichnung.

$$
\tau^e=e,\qquad \log_\tau e=e
$$

$$
\max_{x>0}x^{1/x}=\tau
$$

Sie ist die größte positive Basis mit konvergentem gewöhnlichem unendlichem Potenzturm. Die Exponentialfunktion zur Basis Tau berührt die Identitätsgerade bei Eulerzahl.

$$
\log_\tau x=e\ln x
$$

## 6. Omega-Konstante

$$
\Omega=e^{-\Omega},\qquad \Omega e^\Omega=1
$$

$$
\Omega\approx0{,}56714329
$$

Sie ist der positive Fixpunkt der fallenden Exponentialfunktion zur Basis $1/e$.

Eine weitere Charakterisierung ergibt sich aus der Gleichheit von Logarithmus und seiner Ableitung:

$$
\ln x=\frac1x
\quad\Longleftrightarrow\quad
x=\frac1\Omega.
$$

Der gemeinsame Funktionswert ist Omega.

## 7. Goldener Schnitt

$$
\varphi=\frac{1+\sqrt5}{2},\qquad \varphi^2=\varphi+1
$$

$$
\varphi=1+\frac1\varphi
$$

Der goldene Schnitt ist durch additive und multiplikative Selbstähnlichkeit ausgezeichnet. Seine genauere Rolle in unserer Operatorordnung bleibt offen.

## 8. Numerische Nähe ist keine Identität

Aus der Diagonalspiegelung der p-Einheitsfiguren entsteht

$$
q(2)=\frac{-\ln2}{\ln(1-1/\sqrt2)}.
$$

Dieser Wert liegt nahe bei $1/\sqrt\pi$ und bei Omega, ist aber mit keinem der beiden identisch. Die geometrische Herleitung und die numerische Beobachtung sind getrennt zu behandeln.

Dimensionsbehaftete Größen wie die Lichtgeschwindigkeit besitzen dagegen Zahlenwerte, die von der Einheit abhängen. Die hier betrachteten Konstanten sind dimensionslose mathematische Zahlen.

## 9. Offene Untersuchungen

- Auszeichnung durch Fixpunkte, Symmetrie, Grenzwerte und Selbstähnlichkeit systematisch unterscheiden.
- Beziehungen zwischen Zwei, Eulerzahl, Vier und Pi über konkrete Verfeinerungsprozesse prüfen.
- Kritische Tetrationsbasis und Wurzel Zwei als unterschiedliche ausgezeichnete Basen vergleichen.
- Numerische Ähnlichkeiten nur mit exakter Herleitung als Identitäten anerkennen.

Verwandt: [p-Normen](P_NORMS.md), [Potenzterme](POWERS.md), [Zahlensysteme](NUMBER_SYSTEMS.md).

## 10. Pi als Fläche und Gesamtwinkel (2026-12-14)

$$
\int_{\mathbb R}e^{-x^2}\,dx=\sqrt\pi,\qquad
\int_{\mathbb R}\frac{dx}{1+x^2}=\pi
$$

Die erste Fläche ist die Seitenlänge des flächengleichen Quadrats zum Einheitskreis. Das Doppelte der zweiten Fläche ist der Gesamtwinkel der rationalen Kreisparametrisierung. Die rationale Familie $(1+x^2/n)^{-n}$ verbindet beide Glockenkurven im Grenzwert. Herleitungen und Gamma-Flächenformel: [Analysis](ANALYSIS.md), [Rationale Trigonometrie](RATIONAL_TRIGONOMETRY.md).
