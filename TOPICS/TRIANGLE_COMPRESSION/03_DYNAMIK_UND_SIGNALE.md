# 03 – Dynamik, Widerstandslandkarte und Signale

## 1. Das mechanische Arbeitsbild

Die Kugel bezeichnet eine aktuelle Preisposition. Die Preisachse ist diskret durch handelbare Preisstufen; die sichtbaren wartenden Mengen bilden eine zeitabhängige Widerstandslandkarte. Aggressive Marktteilnehmer nehmen Liquidität in Anspruch, passive Teilnehmer stellen sie bereit oder ziehen sie zurück.

**Wichtig:** Das Bild ist heuristisch. Der Preis ist kein Körper mit Masse, Trägheit, mechanischer Energie oder gespeicherter Kraft. Kauf- und Verkaufsdruck sind Messbegriffe für Aktivitäten, keine Kräfte in Newton. Das Orderbuch ist veränderlich und unvollständig (verdeckte Liquidität, andere Handelsplätze).

Seien $b_t$ bester Bid, $a_t$ bester Ask, $a_t\ge b_t$. Für die Kugel in der Mikrodatenanalyse wählen wir

$$
p_t=\frac{a_t+b_t}{2},\qquad S_t=a_t-b_t
$$

als Midquote und Spread. Beide dienen ausschließlich als beobachtete Referenzen; die Midquote ist kein garantierter Ausführungspreis. Der letzte Handelspreis liefert andere Informationen (abgeschlossene Ausführung). In reinen OHLCV-Daten ist eine belastbare Midquote nicht rekonstruierbar.

## 2. Widerstand, Druck und Veränderung

Für eine Preisdistanz $\delta>0$ definieren wir lokale sichtbare Tiefen:

$$
D^+_t(\delta)=\sum_{a_t\le p_i\le a_t+\delta}Q^{\mathrm{ask}}_t(p_i)
$$

$$
D^-_t(\delta)=\sum_{b_t-\delta\le p_i\le b_t}Q^{\mathrm{bid}}_t(p_i)
$$

Einheit etwa BTC, nicht USD (Umrechnung explizit). Summen über feste Tickzahlen oder relative Preisdistanzen sind alternative feste Konfigurationen. Leere/ungültige Bücher und fehlende Ebenen unterscheiden.

Über ein zurückliegendes Fenster der Dauer $h$ sei $V^+$ aggressiv gekauftes, $V^-$ aggressiv verkauftes Basisvolumen. Arbeitsgrößen:

$$
J^+=V^+/h,\qquad J^-=V^-/h,\qquad J=J^+-J^-
$$

$$
I_{\mathrm{trade}}=\frac{V^+-V^-}{V^++V^-},\qquad
I_{\mathrm{book}}=\frac{D^--D^+}{D^-+D^+}
$$

Division nur bei positivem Nenner. Die Vorzeichenkonvention ist „positiv = eher kaufseitig“. Handelseinstufung bevorzugt anhand des Aggressorflags; alternative Schätzregeln getrennt kennzeichnen. Beide Größen sind verschieden: gehandelte Aktivität versus Bestand im Orderbuch. Das Order-Flow-Imbalance-Konzept bei Cont et al. berücksichtigt zusätzlich Ereignisse an den besten Quotes und ist nicht identisch mit der hier definierten Trade-Imbalance.

Auf einer **festen absoluten Preisstufe** oder in einem eingefrorenen Preisband kann Liquidität bilanziert werden:

$$
\Delta Q=Q_{\mathrm{add}}-Q_{\mathrm{cancel}}-Q_{\mathrm{exec}}+Q_{\mathrm{corr}}
$$

Bei verschobenen Quote-relativen Bändern kommt ein Randeffekt hinzu. Level-2-Bestandsänderungen allein trennen nicht immer Ausführungen und Stornierungen. Datenlücken oder Feed-Korrekturen gehören nicht in die Interpretation. Abbau und Wiederauffüllung getrennt messen.

## 3. Spannung als Arbeitsbegriff

Spannung soll kein mystischer verborgener Wert sein, sondern ein Zustandsvektor aus Geometrie, Liquidität, Veränderungs- und Aktivitätsraten. Ein möglicher rein heuristischer dimensionsloser Richtungsindikator mit Zeithorizont $h$:

$$
\Pi_h^+=\frac{hJ^+}{D^+},\qquad
\Pi_h^-=\frac{hJ^-}{D^-}
$$

$$
\Pi_h=\Pi_h^+-\Pi_h^-
$$

Dies vergleicht zurückliegende Aktivität mit aktuell sichtbarer Tiefe im selben Mengenmaß. Es sagt nicht, dass die zukünftige Aktivität gleich bleibt oder exakt diese Orders verbraucht. Fehlende oder verschwindend kleine Nenner als ungültig markieren, nicht als unendliche sichere Spannung. Separat beschreiben: geometrische Verengung $\Gamma$, Spread, Netto-Tiefenabbau, Quote-Replenishment, Lage $z$ und Volatilität. Erst empirisch prüfen, ob eine Kombination Informationsgehalt hat.

## 4. Laplace- und Schwingungsanalogie

Eine klassische exponentielle Hülle erfüllt

$$
A'=\sigma A,\qquad A(t)=A_0e^{\sigma t}
$$

Ein linearer Korridor erfüllt dagegen $A'=c$ und damit

$$
\frac{d}{dt}\ln A=\frac{c}{A}
$$

Für Kompression ist diese relative Rate negativ und zeitabhängig; ihr Betrag steigt bis zur theoretischen Spitze. Das ist keine Polstelle einer identifizierten Laplace-Übertragungsfunktion. Eine lineare Hülle allein belegt weder Dämpfung durch physikalische Reibung noch künstliche Steuerung.

Die normierte Bewegung kann eine Frequenzkomponente besitzen:

$$
p(t)=M(t)+A(t)z(t)
$$

Falls $z(t)$ näherungsweise schwingt, kann eine lokale Phase/Frequenz geschätzt werden. Kandidaten: alternierende Randkontakte, Autokorrelation oder Spektraldichte auf trendbereinigten Reihen. Keine Periodizität erzwingen. Frequenz und Kompression sind unabhängige Messachsen; bei weniger als wenigen beobachteten Zyklen Frequenz als unsicher kennzeichnen.

## 5. Korrelation und Faltung

Bei gleichmäßig getakteten, reellen Zeitreihen $x_i,y_i$ mit ausreichender Varianz verwenden wir die lag-weise Pearson-Kreuzkorrelation

$$
R_{xy}(\ell)=\frac{\sum_{i\in I_\ell}(x_i-\bar x_\ell)(y_{i+\ell}-\bar y_\ell)}
{\sqrt{\sum_{i\in I_\ell}(x_i-\bar x_\ell)^2\sum_{i\in I_\ell}(y_{i+\ell}-\bar y_\ell)^2}}
$$

$I_\ell$ enthält nur gültige Überlappungen; Mittelwerte und Varianzen beziehen sich auf diese. Positiver Lag heißt: $x$ wird mit späteren Werten von $y$ verglichen. Beispiel: Orderfluss und spätere Midquote-Änderung, nicht rohe nichtstationäre Preisniveaus. Über viele Lags suchen erzeugt Mehrfachtestprobleme; Unsicherheit mit zeitlichen Blöcken bestimmen.

Die kausale diskrete Faltung mit einem Kern $g_j$ lautet

$$
v_i=\sum_{j=0}^{K}g_jx_{i-j}
$$

Sie nutzt ausschließlich gegenwärtige und vergangene Eingaben. Ein normalisierter positiver Kern beschreibt z. B. geglätteten Druck; ein empirisch geschätzter Impulsantwortkern modelliert eine mögliche verzögerte Preisantwort. Parameter und Skalierung auf Trainingsdaten schätzen. Zentrierte gleitende Fenster sind für live verfügbare Merkmale unzulässig.

Die Faltung setzt für ein lineares zeitinvariantes System eine feste Impulsantwort voraus. Marktbedingungen können zustands- und zeitabhängig sein; eine lineare Antwort ist nur ein Vergleichsmodell. Siehe [Analysis](../ANALYSIS.md).

## 6. Gekoppelte Märkte

Spot und Perpetual Futures sind getrennte lokale Orderbücher. Derzeitige Quotes, Trade-Flows und Tiefe sind pro Markt zu führen. Arbitrage, Hedging und gemeinsame Informationsflüsse können Preise koppeln; Preisangleichung bedeutet nicht identische Orderbücher.

Für synchron verfügbare positive Midquotes zweier vergleichbar denominierter Märkte kann ein Log-Preisabstand gemessen werden:

$$
B_t=\ln(p^{\mathrm{perp}}_t/p^{\mathrm{spot}}_t)
$$

Bei verschiedenen Quotewährungen ist deren Umrechnung nötig. Zeitversetzte Korrelation zwischen Märkten ist ein Test auf statistischen Vorlauf, kein Kausalitätsbeweis. Basis, Funding, Liquidationen und Open Interest können später ergänzende Datenebenen sein. Kein Rückgriff auf Daten, die zum Entscheidungszeitpunkt noch nicht eingetroffen waren.

## Offene Hypothesen

- Ist auf der späteren Ausbruchsseite systematisch stärkerer Nettoabbau als auf der Gegenseite beobachtbar?
- Ist erhöhte Aktivität bei nahezu unverändertem Midquote (Absorption) informativer als das Volumen allein?
- Verbessert der getrennt gemessene Druck beider gekoppelter Märkte den geometrischen Ausgangstest?
