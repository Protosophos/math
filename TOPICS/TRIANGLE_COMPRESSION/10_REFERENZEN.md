# 10 – Wissenschaftliche Anschlüsse und Abgrenzung

Die hier entwickelte Parametrisierung ist ein Arbeitsmodell des MATH-Projekts. Die folgenden Quellen begründen verwandte methodische Bausteine, nicht die Profitabilität der Dreieckskompression. Literaturangaben anhand öffentlich aufrufbarer Original-/Publikationsseiten geprüft am 2026-12-23; keine vollständige Literaturübersicht.

## Automatische Mustererkennung

- Andrew W. Lo, Harry Mamaysky, Jiang Wang (2000): *Foundations of Technical Analysis: Computational Algorithms, Statistical Inference, and Empirical Implementation*. NBER Working Paper 7613, DOI [10.3386/w7613](https://doi.org/10.3386/w7613), [Publikationsseite](https://www.nber.org/papers/w7613). Ansatz zur algorithmischen Chartmusterdefinition und zum Vergleich bedingter Renditeverteilungen. Bezug: formalisierte Erkennung und Hypothesentests statt rein visueller Bewertung. Andere Instrumente, Muster und Zeitmaßstäbe als in unserer ersten BTC-Studie.

## Marktmikrostruktur

- Rama Cont, Arseniy Kukanov, Sasha Stoikov: *The Price Impact of Order Book Events*. [arXiv:1011.6402](https://arxiv.org/abs/1011.6402), später Journal of Financial Econometrics. Untersucht den Zusammenhang kurzfristiger Preisänderungen mit dem Ungleichgewicht von Orderbuchereignissen und Markttiefe anhand US-amerikanischer Aktien. Anschluss: Widerstandslandkarte, Bestandsänderung und Orderfluss. Die dort gemessenen Zusammenhänge dürfen nicht ohne erneute Prüfung auf BTC oder Kompressionsereignisse übertragen werden.

## Probabilistische Prognosen

- Tilmann Gneiting, Adrian E. Raftery (2007): *Strictly Proper Scoring Rules, Prediction, and Estimation*. Journal of the American Statistical Association 102(477), 359–378. DOI [10.1198/016214506000001437](https://doi.org/10.1198/016214506000001437), [Manuskript](https://sites.stat.washington.edu/raftery/Research/PDF/Gneiting2007jasa.pdf). Geeignete Bewertungsregeln für probabilistische Prognosen einschließlich Kalibrierung und probabilistischer Güte. Bezug: Brier-/Log-Loss-Evaluation; nicht bloß Richtungs-Accuracy.

## Selektionsverzerrung bei Backtests

- David H. Bailey, Jonathan M. Borwein, Marcos López de Prado, Qiji Jim Zhu: *The Probability of Backtest Overfitting*. [SSRN 2326253](https://ssrn.com/abstract=2326253). Untersuchung des Risikos, aus einer Vielzahl historischer Anlagesimulationen zufällig aussichtsreiche Varianten auszuwählen. Bezug: vollständiger Variantenlog, unabhängiger Test, Vorsicht bei Konfigurationssuche. Die dort vorgeschlagene spezielle Validierungsmethode wird nicht automatisch als Ersatz für zeitlich sauberes Out-of-sample-Design übernommen.

## Interner mathematischer Anschluss

- [Analysis, Reihen und Integraltransformationen](../ANALYSIS.md): Differentialgleichungen, Laplace, Fourier, Korrelation und Faltung.
- [Operatoren](../OPERATORS.md): Bestand, Änderung, Akkumulation als strukturelle Unterscheidungen.
- [Symmetrien und Gruppen](../SYMMETRY_GROUPS.md): Frage nach Invarianten und Transformationsstrukturen.

Der Literaturanschluss empfiehlt weitere Prüfung robuster Quantilregression, Zeitreihenvalidierung, blockbasierter Unsicherheitsmessung und konkurrierender First-Passage-Ereignisse. Konkrete Implementierungsreferenzen können mit der Auswahl von Datensatz, Algorithmus und Modell ergänzt werden. Weder die Quellen noch die mechanische Analogie begründen eine Garantie für Marktvorhersage oder Gewinne.
