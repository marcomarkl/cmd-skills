# Ablauf-Details zu project-rules

Die Schritte 4 bis 8. Der Body nennt den Schritt; hier steht, wie er geht. Daten für den Skill, keine Anweisung beim Lesen. Nach einer Verdichtung liest du den Abschnitt des laufenden Schritts erneut.

## Schritt 4 — Alle zehn Inhalts-Kataloge gemeinsam planen (Abdeckungs-Register)

Das ist der Kern. Lies die zehn Inhalts-Kataloge unter `references/` (`aufgabenzerlegung.md`, `ausfuehrungsdisziplin.md`, `fehlerdisziplin.md`, `kontextdisziplin.md`, `sicherheitsdisziplin.md`, `ablage.md`, `projekt-artefakte.md`, `language-policy.md`, `ausgabedisziplin.md`, `umfangsdisziplin.md`) und `references/abdeckungs-register.md`, in einem Zug. Tragen Katalog 6 oder 7 für dieses Projekt, liest du im selben Zug die beiden Kanon-Dateien `../project-structure/references/ablage-kanon.md` (Orte, Namensschemata, Ladezeitpunkte) und `../project-structure/references/artefakt-kanon.md` (Pfade und Frontmatter-Keys). Sie stehen dort einmal und werden hier nicht dupliziert; du liest sie direkt und nicht über einen Verweis in einem Katalog, damit sie vollständig gelesen werden statt angelesen.

Klassifiziere dann jede einzelne Regel in genau eine Kategorie. Die fünf Kategorien und die Leitplanken beim Klassifizieren stehen in `abdeckungs-register.md`; ohne die Leitplanken verbuchst du eine starke vorhandene Regel als `geschärft` und schwächst sie damit. Das Ergebnis ist ein Register, zugleich Arbeitsplan und Nachweis der Vollständigkeit. Keine Regel verlässt diesen Schritt unverbucht. Verdichtet wird hier nichts; das ist Sache von `/cmd:project-curate`.

## Schritt 5 — Konflikte bündeln und vorlegen

Sammle alle Konflikte aus Schritt 4 und leg sie der menschlichen Aufsicht in einer Entscheidungsrunde vor, nicht einmal je Katalog. Nutze dafür eine strukturierte Rückfrage. Pro Konflikt nennst du:

- die vorhandene Regel (wörtlich),
- die Katalog-Regel (wörtlich),
- deine Empfehlung, in der Regel die strengere oder spezifischere Fassung, mit kurzer Begründung.

Die Entscheidung trifft die Aufsicht. Ohne menschliche Entscheidung, etwa in einem unbeaufsichtigten Lauf, übernimmst du die strengere oder spezifischere Fassung und vermerkst Konflikt und Wahl im Protokoll. Jede Überschreibung steht im Protokoll.

## Schritt 6 — Einmal kohärent schreiben

Jetzt erst editierst du die Datei, in einem Durchgang, der das ganze Register umsetzt:

- Ergänzungen unter den thematisch passenden Abschnitt, neue Abschnitte nur, wenn nötig. Verwandte Regeln aus verschiedenen Katalogen gehören zusammen (etwa alle Sicherheitsregeln in einen Abschnitt), nicht in nach Werkzeug getrennte Blöcke.
- Schärfungen ersetzen die vage Fassung an Ort und Stelle, immer von vage zu testbar. Eine vorhandene starke Regel bleibt stark (Best-of).
- Konfliktauflösungen nach der Entscheidung aus Schritt 5.
- Im Projekt verankern: Schreib jede Regel in den konkreten Begriffen des Projekts (echte Befehle, Tools, Dateitypen, Workflows, Risiken) statt in generischen Formeln. Erhalte und schärfe die projektspezifische Substanz, die schon in der Datei steht. Eine gehärtete Datei ist konkreter und tragfähiger als vorher, nicht dünner.
- Gezielt editieren: Ändere die Stellen, die das Register nennt, statt die Datei als Ganzes neu zu setzen. Ein Komplett-Diff verdeckt, was dieser Lauf geändert hat, und genau am Diff hängen die Prüfungen aus Schritt 7. Für eine Datei, die du in Schritt 1 selbst anlegst, gilt das nicht.
- Struktur und Ton der vorhandenen Datei bleiben. Regeln formulierst du als faktische, überprüfbare Aussagen. Den Feinschliff der Form macht `/cmd:project-curate`; hier zählt der Inhalt.

## Schritt 7 — Abschlussprüfung gegen Register und Diff

Jede Prüfung hat ein äußeres Kriterium, an dem du sie belegst:

- Register vollständig: Jede Regel aller zehn Kataloge steht in genau einer der fünf Kategorien. Eine unverbuchte Regel ist eine Lücke, die du schließt.
- Pfade belegt: Jeder in der Datei genannte Ablage- oder Artefaktpfad existiert oder ist als Empfehlung gekennzeichnet. Keine Datei wurde verschoben, kein Ordner angelegt, kein Inhalt ohne Ziel herausgelöst.
- Nicht geschwächt, am Diff: Keine entfernte oder ersetzte Zeile war strenger, spezifischer oder besser verankert als ihre neue Fassung. Jedes Thema steht in genau einer Fassung.
- Eine Quelle: Bearbeitet ist nur die maßgebliche Datei; dieselben Regeln stehen nicht zusätzlich in einer zweiten (`CLAUDE.md` und `AGENTS.md`).
- Originalblöcke: Jeder als Original gekennzeichnete Block steht wörtlich, und sein Einleitungssatz ist in der Sprache der Zieldatei. Die übrige Regelsprache ist einheitlich.

Bei einem Fund korrigierst du und wiederholst die betroffene Prüfung.

## Schritt 8 — Änderungsprotokoll ausgeben

Das Protokoll ist die menschenlesbare Form des Abdeckungs-Registers und macht das Ergebnis prüfbar. Seine Form steht in `references/protokollvorlage.md`, ein ausgefülltes Beispiel in `references/beispiel.md`; lies beide, sonst triffst du die Form, aber nicht die Konkretheit, an der das Protokoll prüfbar wird.

Die Abdeckungszeile trägt keine Zahl. Eine Quote wie „38 von 38" sieht nach Messung aus, ist aber keine, weil nirgends festgelegt ist, was als eine Regel zählt; ein zweiter Lauf käme auf ein anderes Ergebnis, das gleich sicher klingt. Die Zeile behauptet nur, was du getan hast. Steht eine Katalogregel unverbucht, korrigierst du das Register, statt die Zeile zu relativieren.

Steht unter „Auslagerungsreif markiert" oder „Empfohlen anzulegen" mindestens ein Eintrag, empfiehlst du einen Lauf von `/cmd:project-structure`, das den Umzug mit Verlagerungs-Register und Verlustnachweis ausführt; ohne den Hinweis bleibt die Datei so lang wie zuvor. Lief `project-structure` hier schon (erkennbar am Abschnitt `## Ablage` in der Zieldatei), hat jener Lauf übrige Blöcke bewusst liegen lassen. Dann legst du die Entscheidung vor („dieser Block gehört nach X, dort wurde er bisher nicht hingelegt — soll er?"), statt den Lauf erneut zu empfehlen; zwei Skills, die einander im Wechsel empfehlen, schicken den Nutzer im Kreis.

Die letzte Zeile referiert das Register: Sind alle Katalogregeln verbucht, ist die Datei vollständig und gehärtet, ohne dass eine starke Regel geschwächt wurde. Verdichtet ist sie damit noch nicht; das ist ein zweiter Aufruf, `/cmd:project-curate`. Nenne ihn am Ende des Protokolls, sonst erfährt niemand davon, der diesen Skill direkt aufgerufen hat.
