# cmd: Planungs-Toolkit für Claude Code

Dreizehn Skills in drei Familien: Planen (klären, reviewen, umsetzen, unter einem Goal umsetzen), Projekt einrichten (lotsen, Settings, Ablage, prüfen, härten, kuratieren) und Session (lernen, übergeben, wiederaufnehmen). Der Plugin-Name `cmd` (aus `.claude-plugin/plugin.json`) bildet den Namespace, deshalb beginnt jeder Aufruf mit `/cmd:`.

Installieren in einem Schritt, ab Claude Code 2.1.292:

```bash
claude plugin install cmd --marketplace marcomarkl/cmd-skills
```

Es geht auch über claude.ai, dann lädt Claude Code das Plugin als `cmd@synced`. Beide Wege, Aktualisieren und Entfernen beschreibt das [Root-README](https://github.com/marcomarkl/cmd-skills/blob/main/README.md); Entwurfsnotizen, Messungen und verworfene Ansätze stehen in [`DESIGN.md`](https://github.com/marcomarkl/cmd-skills/blob/main/DESIGN.md).

Die Skills sind deutschsprachige Prompts. Sie steuern Claude auf Deutsch.

## Die Skills und wann du welchen nimmst

| Aufruf | Was er tut | Wann |
|---|---|---|
| `/cmd:plan-grill [vorhaben]` | Interviewt dich zu einem Vorhaben, klärt die Entscheidungen in Abhängigkeits- und Tragweitenreihenfolge (tragende einzeln, unabhängige als Runde, „ja“ nimmt die Empfehlung an), protokolliert sie revidierbar und legt sie nach deiner Bestätigung als Plan an. | Am Anfang, wenn das Vorhaben noch unscharf ist. |
| `/cmd:plan-review [fokus]` | Reviewt den zuletzt erstellten Plan in wechselnden Blickwinkeln und arbeitet die belastbaren Befunde direkt ein. Hat der Plan mehr als sechs Schritte und gibt es ein Werkzeug für Subagenten, prüfen in Runde 1 mehrere Prüfer parallel. | Sobald ein Plan steht, aus `plan-grill` oder `/plan`, bevor du ihn umsetzt. |
| `/cmd:plan-execute [hinweis]` | Verlässt den Plan-Modus, setzt den Plan vollständig um und prüft jeden Schritt an einem beobachtbaren Kriterium. Große Pläne führt er in einer Fortschrittsdatei und lässt sie am Ende unabhängig prüfen. Bei einem Fund außerhalb des Plans oder einer Klassifikator-Blockade hält er an und fragt. | Nach dem Review. |
| `/cmd:plan-goal [hinweis]` | Setzt den Plan statt `plan-execute` unter einem `/goal` um: schneidet vor Schritten ab, die nur du erledigen kannst oder die ohne Rückweg wirken, baut eine prüfbare Bedingung aus Prüfbefehlen, Endprüfer und Turn-Grenze und schlägt sie zur Freigabe vor oder gibt sie als `/goal`-Zeile aus. Passt kein Goal, rät er mit Grund ab. | Nach dem Review, wenn der Plan über mehrere Züge ohne dich laufen soll und sein Ende sich mit Befehlen prüfen lässt. |
| `/cmd:project-setup` | Erhebt vier Fakten am Projekt und gibt die geordnete Aufrufliste der fünf Einrichtungs-Skills aus, je Schritt mit Aufruf, Vorbedingung, angefasstem Bereich und Abnahmekriterium. Richtet selbst nichts ein. | Zuerst, bevor du die fünf einrichtenden `project-`Skills fährst. |
| `/cmd:project-settings` | Setzt die `.claude/settings.json` auf einen festen Kanon, entdoppelt die Permission-Listen, legt den Zeitanker-Hook an und holt Auto-Memory-Einträge in die `CLAUDE.md` oder eine Repo-Datei. | Beim Einrichten eines Projekts, danach bei Bedarf erneut. |
| `/cmd:project-structure [fokus oder pfad]` | Bringt die Ablage auf einen belegten Kanon, sammelt Streudateien ein und schlägt projekteigene Skills, Subagents und `paths:`-Regeln vor. Verschiebt nur mit Verlagerungs-Register und Verlustnachweis. | Wenn die `CLAUDE.md` zuwächst oder Wissen verstreut liegt. |
| `/cmd:project-audit [fokus oder pfad]` | Prüft den projekteigenen Prompttext gegen die Prompting-Leitfäden in dreizehn belegten Befundklassen (darunter Verifikations-Scaffolding, Formatierungsverbote, Denk-Wiedergabe, absolute „nie“-Regeln und stehende Delegationsanweisungen) und legt die Befunde als Plan zur Entfernung vor. | Vor `project-rules`, und für ein Projekt, das früher schon gehärtet wurde. |
| `/cmd:project-rules [pfad]` | Härtet eine bestehende `CLAUDE.md` oder `AGENTS.md` mit zehn Disziplin-Katalogen. Verdichtet selbst nicht, das macht danach `project-curate`. | Wenn die Projektregeln Pflege brauchen. |
| `/cmd:project-curate [pfad]` | Kuratiert die fertig gehärtete Datei ohne Bedeutungsverlust: Floskeln und Redundanz raus, Format nach Inhalt, Wichtiges nach oben, auslagerungsreife Blöcke markiert. Schwächt keine Regel und verschiebt nichts. | Direkt nach `project-rules`; verdichten geht erst, wenn aller Inhalt steht. |
| `/cmd:session-learn [fokus oder aufräumen]` | Wertet den Verlauf der Session aus, leitet dauerhafte Learnings ab, wählt für jedes die billigste dauerhafte Form (Check vor Hook vor Skill vor Regel vor `CLAUDE.md`-Zeile) und legt sie als Plan an. | Am Ende einer Session. |
| `/cmd:session-handoff [fokus]` | Verdichtet den laufenden Arbeitsstand in eine kurze Übergabedatei (eine vorhandene, sonst am Ablage-Ort für Wissen, sonst `HANDOFF.md` im Projektroot), damit ein frisches Fenster ohne den bisherigen Verlauf weiterarbeiten kann. | Wenn das Kontextfenster knapp wird. |
| `/cmd:session-resume [pfad]` | Nimmt die Übergabedatei im frischen Fenster auf, prüft ihren Stand gegen das Projekt, legt den nächsten Schritt vor und räumt die Datei nach deiner Bestätigung weg. | Im neuen Fenster, direkt nach einem Handoff. |

Alle dreizehn tragen `disable-model-invocation: true`. Sie laden nur auf deinen Aufruf hin, nie automatisch; es sind Abläufe, deren Zeitpunkt du bestimmst.

Keiner setzt ein Modell oder eine Denktiefe, sie laufen mit der Einstellung deiner Sitzung. Willst du für einen Lauf mehr Tiefe, heb den Effort der Sitzung.

grill und review teilen sich den Plan nach Gegenstand: grill klärt die Entscheidungen und legt sie als Plan an, review prüft den fertigen Plan in Runden und härtet ihn. Beide schreiben in dieselbe Plandatei, und beide machen ihr Ergebnis über stabile Kennungen zurücknehmbar (grill „nimm Entscheidung 3 zurück“, review „nimm Änderung 2.3 zurück“).

## Pipeline

Die vier plan-Skills bilden eine Kette um den Plan-Modus, jede Naht mit einem klaren Vertrag. Am Ende steht eine von zwei Varianten:

```
plan-grill        →  plan-review  →  plan-execute
 (klärt und baut)    (härtet)        (verlässt den Plan-Modus, setzt um, fragt bei Blockaden)
                                 ↘  plan-goal
                                     (verlässt den Plan-Modus, setzt unter einem /goal um)
```

- grill → review: grill interviewt, gibt die Schlussnotiz aus und legt nach deiner Bestätigung den Plan an, mit Context, globalen Vorgaben, Schritten samt Kriterium, dem Entscheidungs-Ledger und den erhobenen Belegen. Ist der Plan-Modus nicht aktiv, bietet er vorher `EnterPlanMode` an; ein Plan außerhalb des Plan-Modus wäre für review und execute nicht dasselbe Artefakt. `/plan` brauchst du nur, wenn du ohne Interview direkt planen willst.
- review → execute: review arbeitet auf dem bestehenden Plan und härtet ihn in Runden; das Ergebnis ersetzt den Plan. Stammt der Plan nicht aus `plan-grill`, endet der Plan-Modus davor mit seiner Freigabefrage. Die lehnst du ab und rufst `plan-review` auf; freigegeben wird erst, wenn `plan-execute` oder `plan-goal` den Plan-Modus verlässt.
- execute: execute erwartet je Schritt ein beobachtbares Kriterium. Fehlt eins, leitet er das schwächste hinreichende selbst ab.
- goal: goal braucht zusätzlich Kriterien, die ein Befehl mit Ausgabe im Verlauf belegt, weil der Evaluator von `/goal` nur den Verlauf liest. Fehlen sie oder sind sie subjektiv, verweist er auf `plan-execute`. Beide führen dieselbe Fortschrittsdatei, deshalb kann der eine fortsetzen, wo der andere aufhörte.

Jeder Skill ist einzeln nutzbar; die Kette ist ein Angebot, keine Pflicht.

`session-learn` steht quer zu dieser Kette: Es wertet eine ganze Session aus und erzeugt selbst einen Plan, aber über die Arbeitsweise (Learnings für künftige Sessions), nicht über eine Aufgabe. Weil der Plan damit schon existiert, tritt es bei `plan-review` in die Kette ein.

`session-handoff` steht quer zur Zeitachse. Es unterbricht die Kette an beliebiger Stelle, typischerweise mitten in `plan-execute`, und reicht den Stand an ein frisches Fenster weiter, wo `session-resume` ihn aufnimmt und dort fortsetzt, wo die Arbeit abbrach. Bei großen Plänen trägt die Fortschrittsdatei von `plan-execute` diesen Stand mit.

Zwei der drei `session-*`-Skills teilen sich die Session nach Haltbarkeit: `session-learn` nimmt das Dauerhafte (Learnings, die künftige Sessions besser machen) und legt es im Projekt ab, `session-handoff` nimmt das Flüchtige (wo die Arbeit gerade steht) und gibt es ans nächste Fenster. Am Ende einer Session sind beide sinnvoll, in dieser Reihenfolge: `session-learn` belegt die Plandatei, auf die `session-handoff` danach nur noch verweisen muss. `session-resume` ist das zeitliche Gegenstück zu `session-handoff`, derselbe Stand eine Sitzung später.

Die `project-*`-Skills stehen vor der Kette und sind keine Pipeline-Glieder: Fünf bilden die Einrichtungsreihe, ein sechster lotst nur durch sie. Unter den einrichtenden gilt eine Reihenfolge, und zwar aus je eigenem Grund:

```
project-setup  ⇢  project-settings  →  project-structure  →  project-audit  →  project-rules  →  project-curate
 (lotst, führt      (Settings, holt      (Ablage, lagert      (prüft den        (härtet)        (verdichtet)
  nichts aus)        Auto-Memory rein)     Inhalt aus)          Prompttext)
```

`project-setup` steht davor, ist aber kein Glied: Es erhebt vier Fakten am Projekt und gibt die Reihe als Liste aus. Ausgeführt wird nichts, deshalb der gestrichelte Pfeil. Aufrufen musst du die Skills selbst, und das ist Absicht: Ihre Sperre `disable-model-invocation` hält Claude von ihnen fern, und sie für eine Verkettung aufzuheben, öffnete ausgerechnet die schreibenden Skills fürs automatische Laden.

Settings vor rules, weil `project-settings` vorhandene Auto-Memory-Einträge in die `CLAUDE.md` holt. Umgekehrt härtete `project-rules` einen Stand, dem der Import erst danach Rohtext anhängt.

Structure vor rules, weil `project-structure` Inhalt aus der Regeldatei auslagert und den Wegweiser-Abschnitt `## Ablage` schreibt. `project-rules` härtet die Datei danach samt diesem Abschnitt; verdichtet wird sie erst von `project-curate`.

Audit vor rules, weil `project-rules` keine vorhandene Regel schwächen darf. Was ein früherer Lauf geschrieben hat, verbucht es als `bereits vorhanden`, und veralteter Text bliebe stehen. `project-audit` legt ihn vorher zur Entfernung vor.

Curate nach rules ist dieselbe Abhängigkeit von der anderen Seite: Verdichten geht erst, wenn aller Inhalt steht. Zwischen settings und structure gibt es keine belegte Abhängigkeit; ihre Reihenfolge ist Konvention.

Findet `project-rules` auslagerungsreife Blöcke, verschiebt es sie nicht selbst, sondern markiert sie und empfiehlt einen Lauf von `project-structure`. `project-rules` lebt von einem kohärenten Schreibvorgang an einer Datei; ein Umzug über viele Dateien braucht Rückweg und Verlustnachweis je Datei.

Zu `session-learn` ist das Verhältnis komplementär: `project-settings` schaltet das Auto-Memory ab und übernimmt dessen Einträge nach deiner Freigabe ins Projekt; es verschiebt die übernommenen Dateien nach `imported/` und löscht nichts. `session-learn` nutzt das Memory-System nicht.

## Referenz je Skill

Je Skill dieselben sieben Angaben in derselben Reihenfolge. Wie eine fertige Ausgabe aussieht, steht nicht hier: Sieben Skills führen ein vollständiges Beispiel in ihrem `references/beispiel.md`, und die Form der mehrturnigen Abläufe zeigt [`examples/transcripts.md`](https://github.com/marcomarkl/cmd-skills/blob/main/examples/transcripts.md).

### /cmd:plan-grill

- Aufruf: `/cmd:plan-grill` · `/cmd:plan-grill Umstellung des Imports auf Webhooks`
- Argument: das Vorhaben, ein bestehender Plan oder eine einzelne Entscheidung. Leer bestimmt der Skill den Gegenstand aus dem Gespräch; ist er unklar, ist das seine erste Frage.
- Vorbedingung: keine.
- Fasst an: während des Interviews nichts. Danach genau eine Datei, den Plan.
- Freigabe: Zuerst bestätigst du den Gegenstand, den der Skill in einem Satz wiedergibt. Am Ende bestätigst du die Schlussnotiz, dann den Wechsel in den Plan-Modus, falls er nicht aktiv ist. `ExitPlanMode` ruft der Skill nicht auf; das macht `plan-execute` oder `plan-goal`.
- Ergebnis: eine Plandatei mit Context, globalen Vorgaben, nummerierten Schritten mit Kriterium (`automatisch` oder `manuell`, dazu `unabhängig`, wo ein Schritt parallel laufen kann), Entscheidungs-Ledger, den erhobenen Belegen samt Erhebungszeitpunkt und den offenen Punkten, dazu die Schlussnotiz im Chat. Über die Kennung im Ledger nimmst du einzelne Entscheidungen später zurück.
- Randfälle: Bittest du unterwegs um Umsetzung, verweist er auf `plan-execute` (oder `plan-goal`). Auf „weiß nicht“ trägt er seine Empfehlung als vorläufige Entscheidung ein und legt sie in der Schlussnotiz zur Bestätigung vor. Nimmst du eine Entscheidung zurück, gehen die davon abhängigen zurück in den Pool. Ist die Faktenerhebung lang und hängen Entscheidungen an keinem Fakt, darf er die Erhebung einem Subagenten geben und diese Entscheidungen schon währenddessen fragen; in der Regel erhebt er selbst.

### /cmd:plan-review

- Aufruf: `/cmd:plan-review` · `/cmd:plan-review Reversibilität und Rückweg`
- Argument: ein Zusatzfokus, der in den Blickwinkel-Pool aufgenommen wird. Leer stellt der Skill den Pool selbst aus der Aufgabe auf.
- Vorbedingung: ein Plan existiert, aus `plan-grill`, aus `/plan` oder selbst geschrieben.
- Fasst an: den Plan. Quell- und Projektdateien bleiben unberührt.
- Freigabe: keine. Der Skill läuft in Runden, bis die Blickwinkel erschöpft sind, in der Regel nicht vor drei.
- Ergebnis: Der überarbeitete Plan ersetzt den alten, dazu eine Schlussnotiz mit den genutzten Blickwinkeln, dem Ledger der eingearbeiteten Befunde (je mit Blickwinkel), den verworfenen samt Begründung und dem Verweis auf `plan-execute`.
- Randfälle: Hat der Plan mehr als sechs nummerierte Schritte und gibt es ein Werkzeug für Subagenten, prüfen in Runde 1 drei bis fünf Prüfer parallel; die Bestandsprüfung zu Beginn von Runde 2 macht ein frischer Prüfer. Bewertet und eingearbeitet wird nur vom Skill selbst. Stammt der Plan nicht aus `plan-grill`, stellt der Plan-Modus vorher seine Freigabefrage; die lehnst du ab und rufst den Skill auf.

### /cmd:plan-execute

- Aufruf: `/cmd:plan-execute` · `/cmd:plan-execute zuerst die Migration, dann die Tests` · `/cmd:plan-execute gross`
- Argument: ein Hinweis zur Ausführung; `gross` oder `klein` überstimmt die Plangröße. Leer arbeitet der Skill allein nach dem Plan.
- Vorbedingung: ein fertiger Plan im Plan-Modus. Der Skill ruft `ExitPlanMode` selbst auf, und mit deiner Freigabe beginnt die Umsetzung. Auto mode ist der Zielmodus, aber keine Bedingung; ohne ihn kommen Rückfragen.
- Fasst an: was der Plan vorsieht. Bei großen Plänen dazu eine Fortschrittsdatei am Ablage-Ort für Wissen oder als `PLAN-FORTSCHRITT.md` im Projektroot, nie unter `.claude/`.
- Freigabe: Der Skill hält an und fragt, wenn er einen substanziellen Fund außerhalb des Plans macht oder der Sicherheitsklassifikator eine Aktion blockiert. Abweichungen innerhalb eines Planschritts korrigiert er selbst.
- Ergebnis: der umgesetzte Plan, dazu ein Abschlussbericht mit dem Kriterium je Schritt, den Abweichungen samt Ursache und etwaigen offenen Blockern. Committet wird nicht ungefragt.
- Randfälle: Gibt es für einen Schritt ehrlich kein Kriterium, markiert er ihn als erledigt ohne unabhängige Verifikation. Läuft die Sitzung unbeaufsichtigt, wird ein blockierter Schritt zum offenen Blocker. Ein großer Plan (mehr als sechs Schritte oder mehr als zehn Dateien) bekommt die Fortschrittsdatei; jeder Schritt wird direkt nach seiner Verifikation abgehakt, und liegt die Datei beim Start schon vor, setzt der Skill beim ersten offenen Schritt fort. Am Ende prüft ein Prüfer mit frischem Kontext jedes Kriterium am Projektzustand; ohne Werkzeug für Subagenten entfällt das, und der Bericht sagt es. Die Fortschrittsdatei gehört nicht in den Commit, der Bericht bietet an, sie zu löschen. Schritte mit dem Vermerk `unabhängig` können parallel an Subagenten gehen, alle übrigen setzt der Skill selbst um.

### /cmd:plan-goal

- Aufruf: `/cmd:plan-goal` · `/cmd:plan-goal ohne Schritt 5`
- Argument: ein Hinweis zur Ausführung. Leer arbeitet der Skill allein nach dem Plan.
- Vorbedingung: ein fertiger Plan im Plan-Modus, ein in dieser Sitzung freigegebener Plan oder ein Plan, auf den eine Fortschrittsdatei zeigt. Für das Goal selbst gelten die Voraussetzungen weiter unten.
- Fasst an: was der Plan bis zum Schnitt vorsieht, dazu immer eine Fortschrittsdatei im Format von `plan-execute`, mit der Goal-Bedingung im Kopf. Setzt ein Sitzungsziel, entweder über das Werkzeug SetGoal oder über die `/goal`-Zeile, die du selbst eingibst.
- Freigabe: Vor `ExitPlanMode` zeigt der Skill die Bedingung, den Zuschnitt und deine Handgriffe. Gibst du frei, beginnt auf dem SetGoal-Weg die Umsetzung; auf dem `/goal`-Weg gibt der Skill die Zeile aus und beendet den Zug, und die Umsetzung beginnt mit dem Zug, den das eingegebene Goal startet. Auf dem SetGoal-Weg fragt Claude Code zusätzlich mit einem Dialog, bevor das Goal gilt. Unter dem Goal hält der Skill nur bei einem benannten Blocker an: Login oder Zugang, Freigabe, Fund außerhalb des Plans, Klassifikator-Blockade, ein unerfüllbarer Schritt, ein bleibender Befund des Endprüfers.
- Ergebnis: der umgesetzte Teil des Plans, jedes Kriterium mit Befehl und Ausgabe im Verlauf belegt, ein Bericht eines Endprüfers mit frischem Kontext und ein Abschlussbericht. Er nennt das Glied, über das die Bedingung erfüllt ist (Kriterium, Turn-Grenze oder Blocker), und getrennt davon, ob der Plan fertig ist; fertig ist er nur über das Kriterium, dazu deine offenen Handgriffe und die `manuell`-Kriterien zur Abnahme. Committet wird nicht ungefragt.
- Randfälle: Schritte, die nur du erledigen kannst oder die ohne Rückweg wirken (Push, Merge, Deploy, Senden, Löschen ungesicherter Daten), schneiden das Goal davor ab; liegen sie in der Mitte, setzt ein erneuter Aufruf von `plan-goal` oder `/cmd:plan-execute gross` danach fort. Hat der Teil weniger als zwei Schritte, keinen Schritt mit einem Kriterium, das ein Befehl belegt, oder nur subjektive Kriterien, rät der Skill ab und verweist auf `plan-execute`. Passt die Bedingung nicht in 500 Zeichen, fehlt SetGoal oder meldet es einen Fehler, gibt er die `/goal`-Zeile aus. Eine Fortschrittsdatei eines anderen Plans überschreibt er nicht, sondern fragt; ist in einer passenden der erste offene Schritt einer, den nur du erledigen kannst, prüft er zuerst dessen Kriterium. Ohne Plan verweist er auf `/cmd:plan-grill` oder `/plan`. Lehnst du `ExitPlanMode` ab, gibt es kein Goal und keine Umsetzung, nur den Verweis auf `/cmd:plan-review`. Fehlt `ExitPlanMode` (headless), endet er nach der Bedingung.

### /cmd:project-setup

- Aufruf: `/cmd:project-setup`
- Argument: keines.
- Vorbedingung: keine. Er läuft im leeren Ordner und ohne Repo.
- Fasst an: nichts. Er liest nur und führt keinen der Skills aus, die er nennt. `ls` und `git rev-parse` sind per `allowed-tools` vorab genehmigt.
- Freigabe: keine.
- Ergebnis: die geordnete Aufrufliste als Chat-Notiz: Schritt 0 (`git init`, nur ohne Repo), die fünf Einrichtungs-Skills und Schritt 3a (`plan-review` und `plan-execute` nach dem Audit), je mit Aufruf, Vorbedingung, angefasstem Bereich und Abnahmekriterium. Jedes Kriterium ist gekennzeichnet, ob es am Projekt oder nur im Bericht des Laufs ablesbar ist. Ob `project-settings` eine `settings.json` anlegt oder ergänzt, steht an Schritt 1.
- Randfälle: Scheitert eine Erhebung, bricht er nicht ab, sondern kennzeichnet die Feststellung als unbekannt und die daran hängenden Angaben als unbestimmt. Im Unterordner eines bestehenden Repos legt er beide Deutungen offen, statt eine zu wählen. Ohne Repo ist der Projekt-Root das Startverzeichnis. Existieren `CLAUDE.md` und `AGENTS.md` beide als echte Dateien, gibt er den Konflikt weiter, statt das Argument zu setzen. Im leeren Ordner sagt er, dass das Projektprofil von dir kommen muss.

### /cmd:project-settings

- Aufruf: `/cmd:project-settings`
- Argument: keines. Der Kanon steht fest.
- Vorbedingung: keine. Er läuft ohne Repo und im leeren Ordner.
- Fasst an: `.claude/settings.json`. Übernommene Auto-Memory-Einträge schreibt er in die Projekt-`CLAUDE.md` oder eine Repo-Datei und verschiebt die Quelldateien im Memory-Verzeichnis nach `imported/`. Trägt das Projekt Altlasten früherer Fassungen, dazu `.gitignore` und `.claude/skills/`. Die Nutzer-Settings schreibt er nicht.
- Freigabe: eine, gesammelt. Alle Änderungen stehen in einer Vorschau, mit dem Rückweg je Datei: `git restore` bei getrackten, eine `.bak`-Kopie bei untrackten. Den Zeitanker-Hook weist der Skill darin eigens aus, weil ein Hook etwas tut und eine Permission-Regel nur etwas erlaubt. Der Hook gibt jedem Turn Datum und Uhrzeit des Rechners.
- Ergebnis: die geschriebene Datei und ein Bericht. Am Projekt ablesbar ist `autoMemoryEnabled: false`; das ist eine Stichprobe, nicht der ganze Kanon. Ein zweiter Lauf ohne zwischenzeitliche Änderung erzeugt keinen Diff.
- Randfälle: Kandidaten übernimmt er nur aus `.claude/settings.local.json` und sagt dazu, dass eine übernommene allow-Regel erst nach dem Workspace-Trust-Dialog greift. Trägt die lokale Datei schon einen Zeitanker-artigen Hook, legt er das als Befund vor. Eine Zusammenfassung, die mehr freigäbe als die Einzeleinträge, wendet er nur mit deiner Zustimmung an. Ohne Repo entfällt der `.gitignore`-Teil der Altlast-Räumung. Zwei Keys in `~/.claude/settings.json` aus sehr alten Fassungen meldet er nur. Nicht parsebares JSON ist ein Abbruchgrund, dann überschreibt er nichts. Die allow-Regeln wirken erst nach dem Workspace-Trust-Dialog, `deny` und `ask` sofort. Unter `disableAllHooks` oder einer Managed-Vorgabe gegen Hooks bleibt der Zeitanker stumm. Ob `jq` da ist, entscheidet nur, wie gründlich er den geschriebenen Hook prüft.

### /cmd:project-structure

- Aufruf: `/cmd:project-structure` · `/cmd:project-structure nur Entscheidungen` · `/cmd:project-structure docs/`
- Argument: ein Fokus oder ein Pfad, auf den die Inventur eingegrenzt wird. Leer nimmt er das ganze Projekt.
- Vorbedingung: keine gegenüber `project-settings`; die beiden sind unabhängig.
- Fasst an: die Ablage. Er verschiebt Bestand, auch Blöcke aus der Regeldatei an ihren Zielort, benennt nach Zustimmung um, legt fehlende Orte an und schreibt den Wegweiser unter `## Ablage` in die maßgebliche Regeldatei. Vorgeschlagene Artefakte legt er nach Freigabe unter `.claude/` an. Vorhandenes erkennt er, bevor er anlegt: Ein genutzter Issue-Tracker verhindert `backlog/`, ein vorhandenes `docs/adr/` ein zweites `docs/decisions/`, ein generiertes `docs/` jede Ablage darin.
- Freigabe: eine, gesammelt, über alles. Schreiben unter `.claude/` verlangt zusätzlich eine eigene interaktive Bestätigung, weil der Pfad geschützt ist. Tool-gebundene Orte wie `backlog/` legt er nur mit ausdrücklicher Zustimmung an.
- Ergebnis: die bewegten Dateien und ein Bericht, der mit einer Zeilenbilanz schließt. Geht sie nicht auf, meldet er das als Fehler. Verschoben wird per `git mv`, die Historie bleibt erhalten; teilt er eine Quelle auf mehrere Ziele auf, entfernt er sie per `git rm`, Rückweg `git restore --staged --worktree`.
- Randfälle: Bleibt die Freigabe aus, etwa in einem unbeaufsichtigten Lauf, ist die Vorschau das Ergebnis, und er schreibt nichts. Bildet er einen Subagent-Vorschlag aus Anhaltspunkten im Projekt, legt er ihn zur Bestätigung vor; ohne Bestätigung entsteht kein Vorschlag. Eine verweigerte Schreibfreigabe für `.claude/` lässt den Vorschlag als offenen Punkt stehen, und die Quelle bleibt an ihrem Platz. Ohne Repo entfällt `git mv`, jede Quelle wird vorher als `.bak` gesichert, und er bietet an, zuerst ein Repo anzulegen. Im leeren Ordner legt er die `CLAUDE.md` mit nichts als dem Wegweiser an, Rückweg `rm`. Existiert nur eine `AGENTS.md`, trägt sie den Wegweiser. Ist ein Zielname vergeben, nimmt er die nächste freie Nummer; liegt am Zielpfad eine Datei statt eines Verzeichnisses, geht der Konflikt in den Bericht.

### /cmd:project-audit

- Aufruf: `/cmd:project-audit` · `/cmd:project-audit nur die Skills` · `/cmd:project-audit .claude/rules/`
- Argument: ein Fokus oder ein Pfad. Leer prüft er den ganzen projekteigenen Prompttext.
- Vorbedingung: vorhandener Prompttext. In der Kette steht er vor `project-rules`, weil dieses keine vorhandene Regel schwächen darf.
- Fasst an: nur den Plan. Er liest die Regeldatei samt verschachtelten, die projekteigenen Skills mit ihren `references/`, Agents, Regeln und `.claude/settings.json`; geprüft wird, was die Arbeit in diesem Repo steuert, nicht ein Produktordner, den das Projekt ausliefert.
- Freigabe: eine, der Wechsel in den Plan-Modus. Die Befunde bestätigst du nicht vorab; die Kontrolle liegt am Plan.
- Ergebnis: ein Plan mit stabiler Kennung je Befund und den Marken `automatisch`, `manuell` und `unabhängig` an den Schritten, dazu eine Schlussnotiz mit dem geprüften Bestand, den verworfenen Kandidaten und den Beobachtungen ohne Klasse. Angewendet wird er über `plan-review` und `plan-execute`.
- Randfälle: Gibt es weder Regeldatei noch `.claude/`, sagt er das, erzeugt keinen Plan und verweist auf `/cmd:project-setup`. Übersteht kein Befund seine eigene Prüfung, bleibt er ehrlich leer. Ist die `CLAUDE.md` ein Symlink oder eine Import-Hülle, ist `AGENTS.md` der Gegenstand, und er prüft zusätzlich auf Claude-spezifische Anweisungen. Befunde außerhalb des Projekts, etwa in der nutzerweiten `CLAUDE.md`, nennt er als Beobachtung, ohne sie in den Plan zu nehmen.

### /cmd:project-rules

- Aufruf: `/cmd:project-rules` · `/cmd:project-rules AGENTS.md` · `/cmd:project-rules ~/.claude/CLAUDE.md`
- Argument: der Pfad zur Zieldatei. Leer bestimmt der Skill die maßgebliche Datei. Die dritte Form zeigt, dass auch die nutzerweite Regeldatei ein zulässiges Ziel ist, wenn die Regeln über alle Projekte gelten sollen.
- Vorbedingung: keine harte. Empfohlen ist der Lauf nach `project-settings`, `project-structure` und `project-audit`; das sind Reihenfolge-Hinweise, keine Sperren.
- Fasst an: genau diese eine Datei, gesichert vorher über den Git-Stand oder eine `.bak`-Kopie. Existiert keine Regeldatei, bietet er an, eine anzulegen. Er verschiebt nichts.
- Freigabe: Zieldatei und Projektprofil bestätigst du vorab. Alle Konflikte kommen gesammelt in einer Entscheidungsrunde; ohne Antwort übernimmt er die strengere Fassung und vermerkt das.
- Ergebnis: die gehärtete Datei und ein Änderungsprotokoll im Chat. Am Projekt gibt es kein Kriterium, weil der Skill keine Marke hinterlässt; das schwächste hinreichende ist das Abdeckungs-Register in seiner Ausgabe.
- Randfälle: Existiert keine Regeldatei, erzeugt er auf Angebot eine aus den Katalogen. Liegen `CLAUDE.md` und `AGENTS.md` beide als echte Dateien, benennt er das Drift-Risiko, bietet eine Zusammenführung per Symlink an und härtet nur die maßgebliche. Auslagerungsreife Blöcke markiert er und empfiehlt `project-structure` höchstens einmal.

### /cmd:project-curate

- Aufruf: `/cmd:project-curate` · `/cmd:project-curate AGENTS.md`
- Argument: der Pfad zur Zieldatei. Leer bestimmt der Skill sie wie `project-rules` und fragt bei Mehrdeutigkeit.
- Vorbedingung: eine Regeldatei, deren Inhalt steht, deshalb der Lauf nach `project-rules`. Eine Sperre ist das nicht: Lief `project-rules` nicht in derselben Sitzung, liest der Skill die Nichtkürzbarkeits-Marken selbst aus den Katalogen.
- Fasst an: dieselbe Datei, verdichtend. Wird die Datei vom Agenten selbst fortgeschrieben, verankert er eine knappe Pflegeregel. Er verschiebt nichts und legt nichts an.
- Freigabe: keine für die Änderungen selbst. Ist die Zieldatei nicht eindeutig, fragt er einmal danach. Gesichert wird sie vor dem Ändern über den Git-Stand oder eine `.bak`-Kopie.
- Ergebnis: die kuratierte Datei und ein Verdichtungsprotokoll, das mit einer Maß-Zeile beginnt: Zeilen und Zeichen vorher und nachher. Geht die Datei nicht zurück, steht das so da.
- Randfälle: Kommt er an die Nichtkürzbarkeits-Marken nicht heran, verdichtet er die betroffenen Abschnitte nicht und sagt, welchen Weg er genommen hat. Wird das Lesen seines Überarbeitungskatalogs verweigert, hält er an und nennt den Pfad. Fällt bei einer Umstrukturierung fast jede Zeile, darf er die Datei neu schreiben und vermerkt das. Trägt die Datei schon `## Ablage`, legt er übrige Auslagerungsfälle als Entscheidung vor, statt einen weiteren Lauf von `project-structure` zu empfehlen.

### /cmd:session-learn

- Aufruf: `/cmd:session-learn` · `/cmd:session-learn nur die Fehlgriffe` · `/cmd:session-learn aufräumen`
- Argument: ein Fokus für die Retrospektive, oder `aufräumen`: Dann schlägt der Plan zusätzlich vor, Regeln zu streichen oder enger zu fassen, denen der Verlauf dieser Session widersprochen hat; für eine systematische Durchsicht verweist er auf `/cmd:project-audit`. Leer wertet er die ganze Session aus.
- Vorbedingung: eine Session mit Verlauf. Schließ laufende Aufgaben vorher ab und committe sie, denn der Skill belegt die Plandatei.
- Fasst an: nichts an den Zielorten. Geschrieben wird allein der Plan.
- Freigabe: eine, der Wechsel in den Plan-Modus. Die Learnings bestätigst du nicht vorab; zurückgenommen wird am Plan über die Kennung je Learning. Ist der Zielort eines Learnings unklar, fragt er nach.
- Ergebnis: ein Plan mit Ziel-Ort, Beleg und Maßnahme je Learning, dazu eine Schlussnotiz mit den verworfenen Kandidaten. Der Ziel-Ort folgt der billigsten dauerhaften Form: erst ein Test- oder Lint-Check, dann ein Hook oder eine Permission-Regel (nur als freigabepflichtiger Vorschlag), dann Skript oder Skill, dann `paths:`-Regel oder `references/`, zuletzt die Regeldatei.
- Randfälle: Übersteht kein Kandidat den Filter, erzeugt er keinen Plan. Gibt es im Projekt noch keinen Ort für solches Wissen, schlägt er einen vor, statt auf ein nutzerweites Ziel auszuweichen. Ein Learning ohne Projektbezug vermerkt er als außerhalb des Umfangs.

### /cmd:session-handoff

- Aufruf: `/cmd:session-handoff` · `/cmd:session-handoff Schwerpunkt auf die offene Migration`
- Argument: ein Fokus für die Übergabe. Leer verdichtet er den ganzen Stand.
- Vorbedingung: eine Session mit Inhalt. Der Gesprächsverlauf ist die Bedingung, der Projektzustand nur das Belegmittel.
- Fasst an: die Übergabedatei. Er aktualisiert eine vorhandene, sonst schreibt er an den Ort, auf den der Wegweiser `## Ablage` für Wissen zeigt, sonst als `HANDOFF.md` in den Projektroot. Schreibt er eine untrackte Datei ganz neu, sichert er sie vorher als `.bak`.
- Freigabe: keine. Der Aufruf ist die Freigabe, weil eine Rückfrage genau den Zug kostet, für den der Kontext nicht mehr reicht.
- Ergebnis: eine Übergabedatei von höchstens 60 Zeilen, die für sich steht, mit einer Zeile zum Erhebungszeitpunkt (Datum, Uhrzeit, Zeitzone), dazu eine Schlussnotiz mit ihrem Pfad und dem nächsten Schritt. Ihr Abschnitt „Unsicher“ ist der Kern des Skills: Er läuft oft auf einem schon gekürzten Verlauf, und was er nicht belegen kann, steht dort samt Quelle und Prüfweg. Auf eine Plandatei oder eine Fortschrittsdatei von `plan-execute` verweist er, statt sie nachzuerzählen. Den Rückweg nennt er, wenn er die Datei neu angelegt oder überschrieben hat.
- Randfälle: Ohne tragfähigen Stand schreibt er keine Datei. Fehlt der Verlauf, gilt das auch dann, wenn `git status` und `git log` etwas hergeben. Nach der Datei arbeitet er nicht weiter.

### /cmd:session-resume

- Aufruf: `/cmd:session-resume` · `/cmd:session-resume docs/HANDOFF.md`
- Argument: der Pfad zur Übergabedatei. Er ersetzt die Suche. Leer sucht der Skill im Projektroot, am Ort des Ablage-Wegweisers und in einem vorhandenen Doku-Verzeichnis.
- Vorbedingung: eine Übergabedatei aus einer früheren Session.
- Fasst an: zunächst nichts, er liest und prüft. Gelöscht wird die Übergabedatei nur nach ausdrücklicher Bestätigung, mit einem einzelnen `rm` auf genau den genannten Pfad.
- Freigabe: eine, die Löschfrage am Ende. Sie nennt den Rückweg je nach git-Lage und eine vorhandene `.bak`-Kopie, die er selbst nicht anfasst. Ohne Antwort bleibt die Datei liegen und steht als offener Punkt.
- Ergebnis: eine Arbeitsliste als Chat-Notiz, mit dem ersten Schritt konkret ausformuliert, dem Alter der Übergabe und jeder Abweichung zwischen Datei und Projektzustand. Den Abschnitt „Unsicher“ greift er Punkt für Punkt auf, und verworfene Optionen hält er gegen den heutigen Stand. Als Vorgabe des Nutzers nimmt er nur, was die Datei dir ausdrücklich zuschreibt.
- Randfälle: Findet er keine Übergabedatei, sagt er das und endet, statt eine aus git zu rekonstruieren. Bei mehreren Kandidaten nennt er alle mit Pfad und Datum und wählt keinen. Dateien auf `.bak` sind keine Kandidaten. Verweist die Übergabe auf eine Plandatei oder eine Fortschrittsdatei, liest er beide; die Fortschrittsdatei gilt als der genauere Stand, und er schlägt `plan-execute` vor.

## Für welches Modell das gebaut ist

Die Skills sind für Claude Opus 5.5 und Claude Fable 5.2 ausgelegt; die messbaren Fälle der Eval-Suite sind auf beiden gemessen (Stand 0.25.0), für `plan-goal` gibt es keinen Fall. Kein Skill setzt `model` oder `effort` im Frontmatter; sie laufen mit der Einstellung deiner Sitzung. Für Sonnet, Haiku und ältere Modelle gibt es keine Messung, deshalb auch keine Empfehlung, in keine Richtung.

Wie die Skills mit den Unterschieden der Prompting-Leitfäden beider Modelle umgehen und welche Werte die Eval-Suite gemessen hat, steht in [`DESIGN.md`](https://github.com/marcomarkl/cmd-skills/blob/main/DESIGN.md) unter „Abgleich mit den Prompting-Leitfäden“ und „Was die Eval-Suite messen kann und was nicht“.

## Voraussetzungen für `plan-execute`

Zielmodus für die Umsetzung ist der Auto mode. Ohne ihn läuft der Skill ebenfalls, dann mit den üblichen Rückfragen. Laut Doku von Claude Code (Stand 28. November 2026, Version 2.1.331):

- Ab Version 2.1.283 starten interaktive Sitzungen im Terminal und in VS Code im Auto mode, sofern das Modell ihn unterstützt und in deinen User-Settings kein anderer `defaultMode` steht. `claude -p` startet ab 2.1.302 im Manual-Modus.
- Beim Start wählst du ihn mit `claude --permission-mode auto`.
- Gibst du einen Plan frei, bietet Claude Code die Option „Yes, and use auto mode“ an; darüber beginnt die Umsetzung direkt im Auto mode.
- Dauerhaft setzt du ihn mit `permissions.defaultMode: "auto"` in den User- oder Managed-Settings; in Projekt-Settings wird dieser Wert ignoriert.
- Admins können den Auto mode mit der Einstellung `disableAutoMode` abschalten.

Der Auto mode senkt die Zahl der Rückfragen, garantiert aber keine Sicherheit.

## Voraussetzungen für `plan-goal`

`plan-goal` setzt ein Sitzungsziel mit `/goal`: Nach jedem Zug prüft ein getrennter Evaluator, ob die Bedingung erfüllt ist, und solange nicht, arbeitet Claude weiter. Laut Doku von Claude Code (Stand 28. November 2026, Version 2.1.331):

- `/goal` braucht einen vertrauenswürdigen Workspace und ist nicht verfügbar, wenn `disableAllHooks` oder `allowManagedHooksOnly` gesetzt ist.
- Die Bedingung darf bis 4.000 Zeichen lang sein. Der Evaluator führt keine Befehle aus und liest keine Dateien; er urteilt nur über den Verlauf. Deshalb verlangt die Bedingung Befehle, deren Ausgabe im Verlauf steht.
- Ein Goal ändert den Permission-Modus nicht. Soll der Lauf ohne dich durchgehen, wähl beim Verlassen des Plan-Modus Auto mode (siehe oben).
- Mit `/goal` ohne Argument siehst du Bedingung, Laufzeit, Züge, Tokenverbrauch und die letzte Begründung des Evaluators, mit `/goal clear` beendest du das Goal. Ein eigenes Kostenlimit hat `/goal` nicht; die Turn-Grenze in der Bedingung ist weich.

Das Werkzeug SetGoal, über das der Skill das Goal selbst vorschlägt, steht nicht in der Doku. Laut Programmtext gibt es es nur in interaktiven lokalen Sitzungen, und auch dort nicht überall. Fehlt es, gibt der Skill die `/goal`-Zeile aus, die du eingibst; das ist der Regelfall.

## Referenzdateien

Neun Skills laden Referenzdateien nach, sobald sie laufen: `plan-execute` (eine, nur bei einer Klassifikator-Blockade), `plan-goal` (zwei: Ablauf und Beispiel), `plan-grill` und `plan-review` (je ein Ausgabebeispiel), `project-rules` (zehn Kataloge und sieben Arbeitsdateien, dazu die zwei Kanon-Dateien von `project-structure`), `project-audit` (zwei), `project-curate` (zwei, dazu bei Bedarf die Kataloge von `project-rules`), `project-settings` (zwei) und `project-structure` (vier). Diese 32 Dateien liegen im Plugin-Verzeichnis, also außerhalb deines Projekts: installiert unter `~/.claude/plugins/cache/`, über claude.ai synchronisiert unter `~/.claude/plugins/synced/`.

Lesen außerhalb des Arbeitsverzeichnisses braucht eine Freigabe. Gemessen am 28. November 2026 gegen Claude Code 2.1.331: Headless (`claude -p`) im Standardmodus scheitert jeder dieser Zugriffe, auch unter `~/.claude/`, und der Skill hält an, statt aus dem Gedächtnis zu arbeiten. Interaktiv ist das nicht gemessen; die Doku nimmt Dateien, die Claude Code selbst braucht, darunter Plugins unter `~/.claude/`, von Lese-Prompts aus, die Headless-Messung bestätigt das nicht. `project-settings` setzt mit `Read(//**)` die Regel, die das deckt; sie wirkt aber erst nach dem Workspace-Trust-Dialog, also nicht im Lauf, der sie gerade schreibt. Rechne beim ersten Lauf im Projekt mit Rückfragen, headless mit einem Abbruch. Im Dev-Loop mit `--plugin-dir` hilft `--add-dir` auf das Plugin-Verzeichnis.

## Wenn dein Projekt schon einmal gehärtet wurde

`project-settings` räumt Reste älterer Fassungen dieses Plugins weg, sobald es läuft, und nur, was es an einer festen Marke oder einem exakten Wert erkennt:

- einen `SessionStart`-Hook mit der Marke `cmd:project-settings:session-protocol` und die Datei `.claude/skills/session-protocol/SKILL.md` (Projekte, die vor 0.10.0 eingerichtet wurden), weil dieses Protokoll sonst bei jedem Sessionstart weiter lädt;
- den Key `plansDirectory`, aber nur beim exakten Wert `"./plans"` (Läufe bis 0.17.0), und die zugehörige `.gitignore`-Zeile nur zusammen mit dem Key und nur, wenn `plans/` leer ist. Den Ordner `plans/` selbst fasst er nicht an; vorhandene Pläne bleiben liegen, neue entstehen unter `~/.claude/plans/`.

Fremde Hooks und abweichende Werte bleiben stehen, und die Entfernung steht in derselben Vorschau wie alles andere. Zwei Keys in `~/.claude/settings.json` aus Läufen bis 0.9.0, `crossSessionInbound` und `isolatePeerMachines`, meldet er nur. In einem Projekt ohne diese Spuren passiert nichts.

Zwei Dinge holt ein neuer `project-rules`-Lauf nicht nach. Beides ist erwartetes Verhalten:

- Was ein früherer Lauf geschrieben hat, bleibt stehen. Die Best-of-Regel verbucht Vorhandenes als `bereits vorhanden` und schwächt es nie. Das schützt deine eigenen Regeln, hält aber auch Text fest, den die Prompting-Leitfäden inzwischen zum Entfernen empfehlen, etwa einen Abschnitt `## Vor "fertig" verifizieren` oder den Satz „Verfeinere das Verständnis, bis kein Raum für Fehldeutung bleibt“. Dafür ist `/cmd:project-audit` da: Es findet diese Stellen im Wortlaut und legt sie als Plan zur Entfernung vor. Ergänzend prüft der eingebaute Befehl `/doctor prompt-audit` auch nutzerweite und Plugin-Dateien; ersetzen kann er den Skill nicht, die Messung dazu steht in `DESIGN.md`.
- Eine deutsche Paraphrase wird nicht durch das englische Original ersetzt. Steht in deiner Datei eine eigene Fassung einer Regel, die die Kataloge als unübersetzten Originalblock führen, lässt `project-rules` sie stehen. Willst du den gemessenen Wortlaut, entfernst du die Paraphrase selbst und lässt den Lauf die Lücke füllen.

## Ein Skill je Session, besonders in der `project-`Kette

Installiert kosten die Skills beim Sessionstart keinen Kontext: Bei `disable-model-invocation: true` steht laut Doku nicht einmal die Beschreibung im Kontext, und gemessen unterscheidet sich ein Sessionstart mit und ohne Plugin um 0 Tokens. Teuer ist, was ein Lauf an Arbeit auslöst, und das bleibt bis zum Sessionende im Fenster. Wer die fünf Einrichtungsschritte in einer Sitzung hintereinander fährt, trägt alle zugleich. Nimm einen Schritt je Sitzung, dann kostet nur der, den du gerade brauchst. Die Messungen dazu stehen in `DESIGN.md` unter „Kontextlast der Skills“.

## Struktur

```
cmd/
├── .claude-plugin/plugin.json              # Manifest; name "cmd" setzt den Namespace
├── README.md                               # diese Datei
├── evals/                                  # Eval-Suite für die Weiterentwicklung (siehe evals/README.md)
└── skills/
    ├── plan-execute/
    │   ├── SKILL.md
    │   └── references/auto-mode.md         # bei einer Klassifikator-Blockade
    ├── plan-goal/
    │   ├── SKILL.md
    │   └── references/                     # Goal-Werkzeuge, Fortschrittsdatei, Endprüfer und Bericht; Beispiel
    ├── plan-grill/
    │   ├── SKILL.md
    │   └── references/beispiel.md          # Schlussnotiz als Vorbild
    ├── plan-review/
    │   ├── SKILL.md
    │   └── references/beispiel.md          # Schlussnotiz als Vorbild
    ├── project-audit/
    │   ├── SKILL.md
    │   └── references/                     # Befundklassen mit Originalbelegen, Beispiel
    ├── project-curate/
    │   ├── SKILL.md
    │   └── references/                     # Überarbeitungskatalog, Beispiel
    ├── project-rules/
    │   ├── SKILL.md
    │   └── references/                     # zehn Disziplin-Kataloge; Ablauf der Schritte 4 bis 8, Abdeckungs-Register,
    │                                       # Katalogmechanik, Projektprofile, Protokollvorlage, Zieldatei, Beispiel
    ├── project-settings/
    │   ├── SKILL.md
    │   └── references/                     # Permission-Kanon samt Belegen, Hook-Abnahme und Altlast
    ├── project-setup/SKILL.md
    ├── project-structure/
    │   ├── SKILL.md
    │   └── references/                     # Ablage- und Artefakt-Kanon samt Belegen, Ablauf der Schritte 4 und 6 bis 9, Beispiel
    ├── session-handoff/SKILL.md
    ├── session-learn/SKILL.md
    └── session-resume/SKILL.md
```

Skills werden automatisch aus `skills/` entdeckt; der Aufrufname folgt dem Ordnernamen (`plan-execute` → `/cmd:plan-execute`). Namespace, Umbenennen und Entwicklungs-Loop beschreibt [`DESIGN.md`](https://github.com/marcomarkl/cmd-skills/blob/main/DESIGN.md).
