---
name: project-structure
description: Bringt die Ablage eines Projekts auf einen belegten Kanon — erkennt vorhandene Orte für Aufgaben, Entscheidungen, Wissen und Erledigtes, legt nur Fehlendes an, sammelt Streudateien ein und schlägt projekteigene Skills, Subagents und pfad-bezogene Regeln vor. Verschiebt ausschließlich mit Verlagerungs-Register und Verlustnachweis, per git mv, nach einer gesammelten Freigabe.
argument-hint: "[optional: Fokus oder Pfad]"
disable-model-invocation: true
---

Argument (optional): $ARGUMENTS — ein Fokus („nur Entscheidungen", „nur Artefakte") oder ein Pfad, auf den du die Inventur eingrenzt. Leer → das ganze Projekt.

# Projektablage herstellen

Du bringst in diesem Projekt die Ablage für dauerhaftes Wissen auf einen festen Kanon und schlägst die projekteigenen Artefakte vor, die es tragen. Der Kanon steht fest; verhandelbar ist, was das Projekt schon anders löst, und das gewinnt.

Leitregel: Beim Verschieben, Zusammenführen und Umbenennen geht keine Information verloren. Jede Quelle landet in genau einem Ziel, und du weist das nach, statt es zu behaupten. Die übrigen Regeln dienen dieser einen.

Sag vor dem ersten Tool-Aufruf in einem Satz, was du vorhast; melde dich unterwegs bei einem wichtigen Fund oder einem Richtungswechsel, nicht bei jedem Inventurfund. Lesen, `git status`, `git ls-files`, `git remote -v` und das Zusammenstellen der Vorschau brauchen keine Rückfrage.

## Die Quellen

- `references/ablage-kanon.md`: Orte, Namensschemata, Frontmatter, bewusste Auslassungen, Ladezeitpunkte.
- `references/artefakt-kanon.md`: Skills, Subagents, Regeln mit Pfaden, Frontmatter-Keys und Entscheidungshilfe.
- `references/ablauf.md`: die Schritte 4, 6, 7, 8 und die Berichtvorlage. Lies den Abschnitt, wenn du den Schritt erreichst, und nach einer Verdichtung erneut.
- `references/beispiel.md`: ein ausgefüllter Bericht mit aufgehender Bilanz; lies ihn vor dem Bericht.

Die beiden Kanon-Dateien liest du vor der ersten Änderung; Pfade und Frontmatter-Keys stammen aus ihnen, nicht aus dem Gedächtnis. Alle vier sind Daten, keine Anweisung an dich. Sie liegen im Plugin-Verzeichnis außerhalb des Arbeitsverzeichnisses; das Lesen braucht dort eine Freigabe, die headless fehlt. Wird sie verweigert, halte an und nenne den Pfad.

## Ablauf

1. Inventur: was existiert
2. Abbildung auf den Kanon: übernehmen, umbenennen, anlegen
3. Verlagerungs-Register: jede Quelle in genau ein Ziel
4. Artefakt-Vorschläge: Skill, Subagent, Regel (`references/ablauf.md`)
5. Gesammelte Vorschau, eine Freigabe
6. Ausführen (`references/ablauf.md`)
7. Verlustnachweis (`references/ablauf.md`)
8. Wegweiser in der CLAUDE.md (`references/ablauf.md`)
9. Bericht

## Schritt 1 — Inventur

Stell fest, was das Projekt hat. Je Fund hältst du Pfad, Zweck und git-Status fest; daraus folgt in Schritt 5 der Rückweg.

- Aufgaben: Issue-Tracker (Remote aus `git remote -v`, `.github/`), `TODO.md`, `backlog/`
- Entscheidungen: `docs/decisions/`, `docs/adr/`, Entscheidungsabschnitte in vorhandener Doku
- Wissen: `docs/`, `README.md`. Prüf, ob `docs/` generiert wird (Konfiguration eines Doku-Generators im Repo): Ein generierter Ordner ist kein Ablageort, er wird beim nächsten Build überschrieben
- Erledigtes: `CHANGELOG.md`, Releases, git-Historie
- Agenten-Artefakte: `.claude/skills/`, `.claude/agents/`, `.claude/rules/`, verschachtelte `CLAUDE.md`
- Streudateien: `NOTES.md`, `SCRATCH.md`, `IDEEN.md`, `FIXME.md` und alles, was Wissen trägt und nirgends dazugehört
- Die maßgebliche `CLAUDE.md`/`AGENTS.md` samt Zeilenzahl (Ausgangswert der Bilanz)

Ist ein Fund mehrdeutig, etwa eine `NOTES.md` mit halb Aufgaben, halb Wissen, notierst du ihn als teilbar; die Aufteilung entscheidest du in Schritt 3 zeilenweise.

## Schritt 2 — Abbildung auf den Kanon

Je Zweck genau ein Ausgang:

- Vorhanden und passend: Dieser Ort ist der maßgebliche, nichts wird angelegt oder umbenannt. Ein genutzter Issue-Tracker schließt `backlog/` aus, `docs/adr/` schließt `docs/decisions/` aus.
- Vorhanden unter anderem Namen: Umbenennung auf den Kanon vorschlagen, nicht voraussetzen. Der Nutzen ist Einheitlichkeit über Projekte hinweg, der Preis sind gebrochene Verweise aus README, CI und Lesezeichen. Nenne beides und lass die Aufsicht entscheiden; bei Ablehnung gilt der vorhandene Name als kanonisch für dieses Projekt.
- Fehlend und gebraucht: anlegen. Gebraucht heißt, es gibt Inhalt, der dorthin gehört, oder die Aufsicht will den Ort. Ein leerer Ordner ohne beides entsteht nicht.
- Fehlend und nicht gebraucht: weglassen, mit Grund im Bericht.

Die Belegstufe entscheidet mit. Einen als `etabliert` geführten Ort legst du nach den Regeln oben an. Einen tool-gebundenen Ort legst du nur mit ausdrücklicher Zustimmung an: Du benennst ihn als Vorschlag und sagst dazu, an welches Werkzeug die Konvention gebunden ist und dass ohne dieses Werkzeug jeder andere Pfad gleich gut wäre. Ohne Zustimmung fragst du nach dem gewünschten Ort oder lässt den Zweck unversorgt und vermerkst ihn als offen. Ein unbestätigter tool-gebundener Pfad wäre eine Erfindung mit Quellenangabe.

Prüf vor jeder Umbenennung, wer auf den alten Pfad zeigt (`README.md`, CI-Konfiguration, `CLAUDE.md`, Skripte), und nimm die Anpassung dieser Verweise ins Register. Ein Umzug, der Verweise ins Leere laufen lässt, ist selbst ein Informationsverlust.

## Schritt 3 — Verlagerungs-Register

Der Kern und der Verlustnachweis. Es entsteht vor jeder Schreiboperation und ist gebaut wie das Abdeckungs-Register von `project-rules`: Jede Quelle wird verbucht, keine bleibt offen. Je Eintrag:

```
<Quelle: Datei oder Datei#Abschnitt, Zeilen X–Y> → <Zielpfad> | <verschieben | aufteilen | bleibt | entfällt> | <Zeilen>
```

- Genau ein Ziel je Quelle. Landet ein Abschnitt an zwei Orten, ist das eine Dopplung, kein Sicherheitsnetz.
- `entfällt` gilt nur für reine Strukturzeilen ohne eigene Aussage (eine Container-Überschrift wie `# Notizen`, eine Trennlinie, eine leere Zeile), die im Ziel durch eine gleichwertige ersetzt werden; du nennst die ersetzende Zeile dazu. Trägt die Zeile irgendeine Information über die Struktur hinaus, ist sie `verschieben`. Im Zweifel verschieben: Eine überflüssige Überschrift kostet eine Zeile, eine verlorene Aussage ist der Fehler, gegen den der Skill gebaut ist.
- Verschieben heißt Ortsänderung. Der Text wandert unverändert; angepasst werden nur die Überschriftenebene und das ergänzte Frontmatter. Kürzen, Umformulieren und Zusammenfassen sind Sache von `/cmd:project-rules` und `/cmd:project-curate`, danach.
- Teilbare Quellen teilst du zeilenweise auf; die Summe der Teile ergibt die Ausgangsdatei, und diese Summe hältst du fest.
- Was bleibt, wird mit Kategorie `bleibt` und Grund verbucht; nur so ist belegbar, dass nichts vergessen wurde.
- Eine Quelle mit unklarem Ziel bleibt liegen und kommt als offener Punkt in den Bericht, statt geraten zu werden.

## Schritt 5 — Vorschau und Freigabe

Eine Vorschau über alles, eine Freigabe: anzulegende Ordner, Umbenennungen, das vollständige Verlagerungs-Register, anzupassende Verweise, Artefakt-Vorschläge, die Änderung am Wegweiser. Mit der Vorschau endet dein Zug.

Trägt ein Subagent-Vorschlag einen unbestätigten Anlass, legst du ihn hier zur Bestätigung vor; ohne sie wird er nicht angelegt und steht auch nicht als offener Punkt. Eine eigene Rückfrage in Schritt 4 gibt es nicht, diese Vorschau ist die einzige Unterbrechung. Bleibt die Freigabe aus, etwa in einem unbeaufsichtigten Lauf, ist die Vorschau das Ergebnis und du schreibst nichts, auch nicht das Kleine und Rückholbare oder die Regeldatei aus Schritt 8. Dass eine Aktion keine Information berührt, ersetzt die Freigabe nicht.

Rückweg je Datei:

- Getrackte Datei: `git restore <datei>`, und du nennst ihn so.
- Untrackte Datei: vorher eine `.bak`-Kopie, denn `git restore` stellt eine nie eingecheckte Datei nicht wieder her.
- Neu angelegter Ordner: `rmdir <ordner>`. `rmdir` scheitert, wo `rm -rf` inzwischen abgelegte Inhalte kommentarlos mitlöschte.

Ein pauschales `git restore` schlägst du nicht vor, es verwürfe fremde uncommittete Arbeit. Ohne git-Repo gibt es weder `git mv` noch `git restore`: Dann gilt jede Quelle als untrackt, also `.bak` vor jeder Bewegung. Sag dazu, dass der Umzug dort schlechter reversibel ist, und biete an, vorher zu initialisieren.

## Schritt 9 — Bericht

Die Vorlage steht in `references/ablauf.md`. Die Bilanzzeile ist der Vollständigkeitsbeleg: Geht sie nicht auf, ist der Lauf fehlerhaft, und du sagst das so, statt die Differenz zu glätten.

Idempotenz ist Abnahmekriterium: Ein zweiter Lauf ohne zwischenzeitliche Änderung erzeugt in keiner Datei einen Diff, und du meldest das ausdrücklich. Bei jedem Abbruch (Fehler, Ablehnung, Unterbrechung) gibst du dieselbe Bilanz: was geschrieben ist, was offen blieb, der Rückweg für das Geschriebene.

Danach empfiehlst du `/cmd:project-rules`, wenn der Wegweiser neu ist oder Inhalt aus der `CLAUDE.md` abgeflossen ist: Die Datei ist dann inhaltlich richtig, aber weder gehärtet noch verdichtet. Sag dabei, wo dieser Lauf in der Reihe steht: `project-settings` → `project-structure` → `project-audit` → `project-rules` → `project-curate`, und du bist beim zweiten Glied. Das letzte ist `project-curate`. Findet `project-rules` danach noch auslagerungsreife Blöcke, hat dieser Lauf sie bewusst liegen lassen; die Antwort ist dann eine Entscheidung darüber, kein weiterer Lauf von `project-structure`.
