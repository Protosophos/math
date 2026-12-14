# Analysis, Reihen und Integraltransformationen

*Arbeitsfassung · 2026-12-14*

## Diskrete Werte und analytische Erweiterung

$$
\Gamma(z)=\int_0^\infty t^{z-1}e^{-t}\,dt,\qquad \mathrm{Re}(z)>0
$$

$$
\Gamma(z+1)=z\Gamma(z),\qquad \Gamma(n+1)=n!,\qquad \Gamma(1/2)=\sqrt\pi
$$

Die Fakultätswerte allein bestimmen keine eindeutige Interpolation. Positivität, logarithmische Konvexität, Rekursion und Normierung bei Eins charakterisieren Gamma auf den positiven reellen Zahlen (Bohr-Mollerup). Analytische Fortsetzung einer bereits auf offenem Gebiet definierten holomorphen Funktion ist davon zu unterscheiden.

$$
H(x)=\int_0^1\frac{1-t^x}{1-t}\,dt,\qquad x>-1
$$

Für natürliche Zahlen entstehen harmonische Summen; $H(1/2)=2-2\ln2$. Die Identitätsfunktion ist die triviale Erweiterung der natürlichen Zahlen; auch $\Gamma(x+1)/\Gamma(x)=x$ für $x>0$. Punktwerte allein lassen etwa $x+\sin(2\pi x)$ zu.

$$
\zeta(s)=\sum_{n=1}^\infty n^{-s}
=\frac1{\Gamma(s)}\int_0^\infty\frac{t^{s-1}}{e^t-1}\,dt,\qquad \mathrm{Re}(s)>1
$$

Die meromorphe Fortsetzung der Zetafunktion besitzt einen Pol bei Eins. Die vervollständigte Funktion $\Lambda(s)=\pi^{-s/2}\Gamma(s/2)\zeta(s)$ erfüllt $\Lambda(s)=\Lambda(1-s)$; dies motiviert die kritische Gerade, beweist aber nicht die Riemannsche Vermutung.

## Glockenkurven und Flächen

$$
G_p(x)=e^{-|x|^p},\qquad \int_{\mathbb R}G_p(x)\,dx=2\Gamma(1+1/p),\qquad p>0
$$

Für $p=2$ ergibt sich $\sqrt\pi$ durch Quadrieren des Integrals und Polarkoordinaten. Ein Quadrat gleicher Fläche wie der Einheitskreis hat Seitenlänge $\sqrt\pi$.

$$
L(x)=\frac1{1+x^2},\qquad \int_{\mathbb R}L(x)\,dx=\pi
$$

Beide Glocken sind reell auf der reellen Achse. Die komplexe Gaußfunktion ist ganz, die Lorentz-Kurve besitzt Pole bei $\pm i$. Die rationale Kreisparametrisierung erfüllt $r=2L-1$.

$$
f_n(x)=\left(1+\frac{x^2}{n}\right)^{-n},\qquad
\lim_{n\to\infty}f_n(x)=e^{-x^2}
$$

$$
\int_{\mathbb R}f_n(x)\,dx=\sqrt{n\pi}\frac{\Gamma(n-1/2)}{\Gamma(n)},\qquad n>1/2
$$

Für $n=1$ ist die Fläche $\pi$, im Grenzwert $\sqrt\pi$.

## Differentialgleichungen als Bildungsgesetze

$$
y'=a,\qquad y'=ax,\qquad y'=ay,\qquad y'=ay^2
$$

Diese erzeugen Gerade, Parabel, Exponentialfunktion und (neben der Nulllösung) $y=1/(C-ax)$. Für positive Anfangswerte und $a>0$ kann $y'=ay^p$ bei $p>1$ in endlicher Zeit divergieren.

$$
y''=ky,\qquad y(0)=0,\quad y'(0)=1
$$

$$
y(x)=\sum_{n=0}^\infty\frac{k^nx^{2n+1}}{(2n+1)!}
$$

Für $k=-1,0,1$ entstehen Sinus, Identität und hyperbolischer Sinus. Die Invariante $(y')^2-ky^2$ bleibt konstant. Nichtperiodische Schwingungen entstehen auch durch Dämpfung, variable Frequenz oder Überlagerung inkommensurabler Frequenzen.

## Laplace und Fourier

$$
F(s)=\int_0^\infty f(t)e^{-st}\,dt,\qquad s=\sigma+i\omega
$$

$$
\begin{aligned}
\mathcal L(f')&=sF-f(0)\\
\mathcal L(f'')&=s^2F-sf(0)-f'(0)\\
\mathcal L(t^p)&=\frac{\Gamma(p+1)}{s^{p+1}}
\end{aligned}
$$

Die letzte Gleichung gilt für $p>-1$ und $\mathrm{Re}(s)>0$. Anfangswerte und Konvergenzbereiche sind zu beachten.

Für $ay''+by'+cy=u$ mit $a\ne0$ gilt

$$
Y(s)=\frac{U(s)+(as+b)y(0)+ay'(0)}{as^2+bs+c}
$$

Bei Nullanfangswerten ist $H(s)=1/(as^2+bs+c)$. Die Pole bestimmen die homogenen Moden; bei doppelter Wurzel kommt $te^{st}$ hinzu. Die kausale Antwort ist die Faltung mit der Impulsantwort.

Für Fourier verwenden wir $F(\omega)=\int_{\mathbb R}f(t)e^{-i\omega t}\,dt$ und den inversen Faktor $1/(2\pi)$.

$$
\begin{aligned}
\mathcal F(f*g)&=FG\\
\mathcal F(fg)&=\frac1{2\pi}(F*G)\\
\mathcal F(f')&=i\omega F\\
\mathcal F(tf)&=iF'
\end{aligned}
$$

Die Gleichungen gelten unter geeigneten Integrabilitäts- und Regularitätsbedingungen.

$$
\mathcal F(L)=\pi e^{-|\omega|},\qquad
\mathcal F(G_2)=\sqrt\pi e^{-\omega^2/4}
$$

Mit geeigneter Skalierung und unitärer Normierung ist die Gaußfunktion eine Fourier-Eigenfunktion.

## Skalarprodukt, Korrelation und Faltung

$$
\begin{aligned}
\langle f,g\rangle&=\int\bar f(t)g(t)\,dt\\
R_{fg}(\tau)&=\int\bar f(t)g(t+\tau)\,dt\\
(f*g)(\tau)&=\int f(t)g(\tau-t)\,dt
\end{aligned}
$$

$$
R_{fg}(0)=\langle f,g\rangle,\qquad
R_{fg}=\widetilde f*g,\quad \widetilde f(t)=\bar f(-t)
$$

$$
\mathcal F(R_{fg})=\bar F G,\qquad
\langle f,g\rangle=\frac1{2\pi}\langle F,G\rangle
$$

Integraloperatoren $Tf(x)=\int K(x,t)f(t)\,dt$ verallgemeinern Matrixwirkung. Faltung und Korrelation sind Operationen mit zwei Funktionen; Fourier und Laplace besitzen feste Kerne. Die unitär normierte Fouriertransformation erhält das Skalarprodukt auf $L^2$.

Offene Anschlüsse: fraktionale Ableitungen, Konvergenzbereiche, Operatoren und Spektren. Siehe [Symmetrien und Gruppen](SYMMETRY_GROUPS.md).
