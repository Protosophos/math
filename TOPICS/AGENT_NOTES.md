# Agenten-Notizen und History

## Konsolidierter Stand (2026-12-23)

- Nutzerziel: mathematische Struktur durch kleine überprüfbare Schritte verstehen, nicht Rechenfertigkeit trainieren.
- Ablage: ein gemeinsamer Ordner TOPICS, zunächst eine Datei pro Thema. Erst bei Bedarf später aufteilen oder zusammenfassen.
- Aktueller Einstieg: OPERATORS.md, Successor, Wiederholung, Reihen-/Paralleloperationen, Invarianten, Schnittflächen, Fixpunkte, Richtungen.
- Fachliche Themen: OPERATORS.md, P_NORMS.md, POWERS.md, NUMBER_SYSTEMS.md, CONSTANTS.md. Fixpunkte zunächst in POWERS.md und OPERATORS.md; keine separate Datei nötig.
- Neue eigenständige Themen: ANALYSIS.md (Gamma, Zeta, Glockenkurven, Differentialgleichungen, Fourier/Laplace), RATIONAL_TRIGONOMETRY.md (Cayley, Dreiecke, Gruppenoperation), SYMMETRY_GROUPS.md (Parität, Hilbert-Räume, U(1), U(2), SU(2)).
- NUMBER_SYSTEMS.md erweitert um die drei Algebren mit verallgemeinerter Einheit, Exponential- und Cayley-Darstellung, Dualzahlen und Matrixanschluss. P_NORMS.md, OPERATORS.md und CONSTANTS.md um neue Beziehungen ergänzt.
- Eigenständiges Forschungsgebiet [Dreieckskompression](TRIANGLE_COMPRESSION/README.md): Geometrie, Invarianten, lineare Hüllkurven, mechanisches Arbeitsbild, Datenvertrag, kausaler Detektor, Umgebungsanalyse, Stochastik und ökonomische Validierung. Mehrere Dokumente in einem vom Nutzer ausdrücklich gewünschten Unterverzeichnis; alle empirischen Hypothesen offen.
- Vorhandene physikalische Dokumente bleiben unverändert. OPERATOR_MATRIX.md bezeichnet dort eine andere Operatorik.
- Offene Vermutungen nicht als bewiesen ausgeben. Bei 0 und ∞ Definitionsbereiche und Grenzwerte explizit unterscheiden.
- Repository ist öffentlich: nur projektbezogene fachliche Notizen, keine privaten Gesprächsdaten oder Geheimnisse.

- Darstellungsstandard: sämtliche Formeln in GitHub-LaTeX; klare Strukturtafeln, kurze Erläuterungen, zentrale Identitäten abgesetzt.

## History

- 2026-12-13: Themenablage begonnen, Operatoren als erste Arbeitsfassung dokumentiert. Nutzer möchte die Datei prüfen, bevor weitere Themen angelegt werden.

- 2026-12-13: Operatorendatei typografisch und strukturell gestrafft; Darstellungsstandard in AGENTS.md verankert.

- 2026-12-13: Nutzer meldete GitHub-Renderfehler bei operatorname und optionalem Zeilenabstand; beide im Quelltext korrigiert, Kompatibilitätsregel ergänzt. Browserprüfung noch offen.

- 2026-12-13: P_NORMS.md angelegt: p-Normen, Quasinormen, Flächen/Umfang, Skalierung, exakte Kreisbogen-Spiegelung, Diagonal-Involution und offene numerische Vergleiche. LaTeX-Kompatibilitätsregeln berücksichtigt.

- 2026-12-13: Drei weitere Themen angelegt: Potenzterme/Tetration, Zahlensysteme und ausgezeichnete Konstanten. Bekannte Identitäten, Arbeitsbilder und offene Fragen getrennt; Querverweise ergänzt. Browserdarstellung nicht geprüft.

- 2026-12-14: Gesprächsergebnisse in acht Themendateien einschließlich Agenten-Notizen konsolidiert. Fachliche Aussagen von offenen Anschlüssen getrennt; private Gesprächsinhalte und Gedichte nicht übernommen. Browserdarstellung nicht geprüft.

- 2026-12-23: Forschungsfundament für Dreieckskompression in `TOPICS/TRIANGLE_COMPRESSION/` angelegt. Formale Identitäten von offenen Markthypothesen getrennt; Pilotparameter sind nicht empirisch kalibriert. Noch keine Daten ausgewertet und keine Handelsleistung gemessen.

- 2026-12-23: Renderproblem „Missing open brace for subscript“ in Dreieckskompression gemeldet. Sämtliche dortigen Formeln auf geschützte GitHub-Math-Delimiter und explizit geklammerte Indizes/Exponenten umgestellt; mathematische Inhalte unverändert. Formelsatz-Regel in AGENTS.md angepasst.

## Nächster Anschluss

Nächster bevorzugter Schritt: Matrixdarstellung der verallgemeinerten Einheit in NUMBER_SYSTEMS.md ausarbeiten (Eigenwerte, Jordanform, Generatoren, Erhaltungsformen, Übergang zwischen elliptischem, parabolischem und hyperbolischem Typ). Weitere Wege: Quaternionen/Clifford, höhere Dualzahlen, projektive Geometrie, elliptische Kurven. Bei späteren Sitzungen diese Notizen und relevante Themen lesen. History knapp halten; Git bewahrt ältere Fassungen.

Dreieckskompression: zuerst die reine Geometrie und synthetische Replays (E001–E004), dann einen historischen Ereigniskatalog. Siehe [Roadmap](TRIANGLE_COMPRESSION/09_EXPERIMENTE_UND_ROADMAP.md).
