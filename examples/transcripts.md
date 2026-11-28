# Beispiel-Transkripte: erwartete Ausgabeform der Skills

Diese Datei dokumentiert die erwartete Form der Abläufe, die `scripts/smoke.sh` nicht erreicht: Bei den mehrschrittigen Skills sieht ein `claude -p`-Einzelaufruf nur den Eröffnungszug, bei `session-handoff` nur den Zweig ohne Gesprächsverlauf. Sie ist kein Test, sondern Referenz dafür, wie die Ausgabe gegliedert sein soll.

Das Repo hat drei Testartefakte mit getrennten Aufgaben. Diese Datei zeigt die Form der vollen mehrturnigen Abläufe. Den Ladecheck übernimmt `scripts/smoke.sh` (ein Lauf je Skill, Mustervergleich auf den Eröffnungszug), die Qualität der Ausgabe prüft die Eval-Suite unter `cmd/evals/` (drei Läufe je Fall, Grader gegen Datei, Verlauf und Antwort, Vergleich Stand gegen Stand). Sieben Skills führen in `references/beispiel.md` ein vollständig ausgefülltes Einzelbeispiel, das sie zur Laufzeit laden: `plan-goal`, `plan-grill`, `plan-review`, `project-audit`, `project-curate`, `project-rules` und `project-structure`. Diese Datei zeigt dagegen den Ablauf über mehrere Turns.

## plan-grill

**Eröffnungszug:** der Gegenstand in einem Satz wohlwollend wiedergegeben (Steelman), mit der Bitte, ihn zu bestätigen. Ist er unklar, ist genau das die erste Frage. Die Fakten, an denen Entscheidungen hängen, erhebt der Skill vor der ersten Frage, die von ihnen abhängt. Keine Datei wird geschrieben.

**Danach die Fragen.** Eine Entscheidung, an der andere hängen, kommt allein. Voneinander unabhängige Entscheidungen derselben Stufe kommen als nummerierte Runde von höchstens vier, je mit Empfehlung und so formuliert, dass „ja“ sie annimmt; bei abzählbaren Optionen über `AskUserQuestion`, sonst als Prosa. Eine Runde sieht so aus:

```
1. <Entscheidung> · hängt daran: <…>. Optionen: a) … b) …. Empfehlung: a, weil …
2. <Entscheidung> · … Empfehlung: b, weil …
„ja“ übernimmt alle Empfehlungen; sonst etwa „2: b“.
```

Auf „weiß nicht“ trägt der Skill seine Empfehlung als vorläufige Entscheidung ein. Nimmst du eine frühere Entscheidung zurück, gehen die davon abhängigen zurück in den Pool.

**Schlussnotiz** (nach erschöpften Entscheidungen), als Chat-Notiz. Sie trägt ohne den Interviewverlauf; die vollständige Form steht in `cmd/skills/plan-grill/references/beispiel.md`, hier nur das Gerüst:

```
## Ziel
<ein Satz>

## Bestätigte Entscheidungen, als Vorgaben
1. …

## Nicht gefragte Entscheidungen, mit Default und Grund
- <Entscheidung>: <Default>, <Grund>

## Vorläufig, zur Bestätigung
- V1: <Empfehlung, Antwort war „weiß nicht“>

## Offene Punkte für den Plan
- …

## Entscheidungs-Ledger
| # | Entscheidung | Gewählt | Kurzbegründung | Status |
```

Danach die Bitte um Bestätigung, dass das Verständnis gemeinsam ist, und hier endet der Zug. Rücknahme per Kennung: „nimm Entscheidung 2 zurück“.

**Nach der Bestätigung** folgt der zweite und letzte Schreibzug. Ist der Plan-Modus nicht aktiv, ruft der Skill zuerst `EnterPlanMode` auf und wartet die Zustimmung ab. Dann entsteht die Plandatei mit Context (Ziel und Anlass), den globalen Vorgaben, nummerierten Schritten mit Kriterium (`automatisch` oder `manuell`, dazu `unabhängig`, wo parallel möglich), dem Entscheidungs-Ledger als eigenem Abschnitt, den Belegen aus dem Faktenvorlauf samt Quelle und Erhebungszeitpunkt und den offenen Punkten. Abschließend der Verweis auf `plan-review`. `ExitPlanMode` ruft der Skill nicht auf, die Freigabe kommt erst mit `plan-execute`. Umgesetzt wird nichts, auch nicht auf Bitte.

## plan-review

**Eröffnungszug:** Einordnung (Aufgabenart in einem Satz, Ziel als Steelman, Kandidaten-Pool an Blickwinkeln) und der erste Blickwinkel. Stammt der Plan nicht aus `plan-grill`, endet der Plan-Modus davor mit seiner Freigabefrage; die wird abgelehnt, dann `plan-review` aufgerufen.

**Schlussnotiz** (nach erschöpften Blickwinkeln), als Chat-Notiz, nicht in den Plan. Die vollständige Form steht in `cmd/skills/plan-review/references/beispiel.md`:

```
## Blickwinkel je Runde
1. … 2. … 3. …

## Ledger der eingearbeiteten Befunde
| Kennung | Kurzbefund | Schwere | Blickwinkel | Planschritt |

## Verworfen, mit Begründung
- Runde 1: „<Befund>“: <Ein-Satz-Begründung>

## Status
Blickwinkel erschöpft nach N Runden.
```

Der Plan selbst wurde in den Runden direkt geändert. Rücknahme per Kennung: „nimm Änderung 2.3 zurück“. Danach der Verweis auf `plan-execute`.

**Großer Plan** (mehr als sechs Schritte und ein Werkzeug für Subagenten): Runde 1 startet drei bis fünf lesende Prüfer parallel, je einer pro Blickwinkel; ihre Befunde tragen alle die Rundenkennung 1.n, eingearbeitet vom Skill selbst. Die Bestandsprüfung zu Beginn von Runde 2 macht ein frischer Prüfer. Ohne Werkzeug für Subagenten läuft auch ein großer Plan seriell.

## plan-execute

**Eröffnungszug:** ruft `ExitPlanMode` auf, um den freigegebenen Plan umzusetzen. Die Umsetzung beginnt erst nach der Freigabe.

**Großer Plan:** vor dem ersten Schritt die Fortschrittsdatei, am Ort, auf den der Ablage-Wegweiser für Wissen zeigt, sonst als `PLAN-FORTSCHRITT.md` im Projektroot:

```
# Fortschritt: <Planpfad>
Start: <Zeitpunkt> · Start-Commit: <hash> (oder „kein Versionsstand“)
- [x] 1 <Titel> · Kriterium: <…> · Ergebnis: <…>
- [ ] 2 <Titel> · Kriterium: <…> · Ergebnis:
## Abweichungen
## Blocker
```

Jeder Schritt wird direkt nach seiner Verifikation abgehakt. Nach dem letzten Schritt prüft ein Prüfer mit frischem Kontext jedes Kriterium am Projektzustand: je Schritt bestanden, nicht bestanden oder nicht prüfbar, mit Beleg. Ohne Werkzeug für Subagenten entfällt diese Endprüfung, und der Bericht sagt das.

**Abschlussbericht** (Chat-Notiz, nach der Umsetzung), das Ergebnis im ersten Satz: je Planschritt, was umgesetzt und womit verifiziert wurde (beobachtetes Kriterium und Ergebnis); aufgetretene Abweichungen samt Korrektur; Klassifikator-Blockaden und Reaktion; substanzielle Funde außerhalb des Plans und wie der Nutzer entschied; offene Blocker; bei großen Plänen das Ergebnis der Endprüfung und der Pfad der Fortschrittsdatei samt Angebot, sie zu löschen; zuletzt der Commit-Status mit Angebot und dem nächsten Schritt.

## plan-goal

**Eröffnungszug:** Der Skill liest `references/ablauf.md` und eine vorhandene Fortschrittsdatei, schneidet den Plan zu, prüft die Eignung und bestimmt den Weg, alles noch im Plan-Modus. Ohne Plan verweist er auf `plan-grill` oder `/plan` und endet; diesen Zweig prüft `scripts/smoke.sh`. Keine Datei wird geschrieben.

**Abraten**, wenn der zugeschnittene Teil weniger als zwei Schritte hat, kein Kriterium sich mit einem Befehl belegen lässt oder die Kriterien subjektiv sind:

```
Kein Goal. <Grund, am Plan belegt>. Der Evaluator urteilt nur über den Verlauf; ein Goal liefe
bis zur Turn-Grenze, ohne dass „fertig“ prüfbar wäre.
Setz den Plan mit /cmd:plan-execute um.
```

**Sonst die Ausgabe vor `ExitPlanMode`:**

```
Zuschnitt: Das Goal umfasst die Schritte <a> bis <b>. Schritt <c> (<Push, Freigabe, …>) bleibt
dein Handgriff nach dem Goal.
Weg: /goal-Zeile | SetGoal
Bedingung (<n> Zeichen): <Endzustand mit Prüfbefehlen und exit=$?>, und der zuletzt zitierte
Bericht des Endprüfers meldet die Goal-Schritte als bestanden oder nicht prüfbar mit Grund,
oder <N> Züge sind erreicht[, oder die letzte Antwort meldet einen Blocker, den nur der Nutzer
lösen kann, mit Art und Beleg]
Ein Goal ändert den Permission-Modus nicht; für einen unbeaufsichtigten Lauf Auto mode wählen.
```

Die Blockadeklausel in eckigen Klammern steht nur auf dem `/goal`-Weg; N ist max(10, 3 × Goal-Schritte). Dann `ExitPlanMode`. Headless gibt es weder `ExitPlanMode` noch SetGoal; der Skill endet dort nach der Bedingung mit dem Hinweis, den Plan-Modus zu verlassen und ihn erneut aufzurufen.

**Nach der Freigabe** legt er die Fortschrittsdatei an, im Format von `plan-execute` mit der Kopfzeile `Goal-Bedingung: …` und der Marke `· Goal` an den Goal-Schritten. Auf dem `/goal`-Weg folgt die Zeile `/goal <Bedingung>` mit den Voraussetzungen (vertrauenswürdiger Workspace, Hooks nicht gesperrt), und der Zug endet; den nächsten Zug startet das Goal. Auf dem SetGoal-Weg nennt er ein aktives Goal, schlägt die Bedingung mit Freigabedialog vor und beginnt sofort mit der Umsetzung.

**Unter dem Goal** endet jeder Zug mit `Zug k von N, Schritt x von y`; jedes Kriterium steht als Befehl mit Ausgabe im Verlauf. Bei einem Blocker trägt er Art und Beleg in die Fortschrittsdatei ein, pausiert auf dem SetGoal-Weg mit PauseGoal und schreibt die Blocker-Meldung samt Bericht als normale Antwort. Im letzten Zug laufen alle Prüfbefehle erneut, `cat` der Fortschrittsdatei und der zitierte Bericht des Endprüfers stehen im Verlauf, dann der Abschlussbericht: das Glied, über das die Bedingung erfüllt ist, ausdrücklich als erfüllt benannt, und getrennt davon, ob der Plan fertig ist (nur über das Kriterium), offene Handgriffe, `manuell`-Kriterien zur Abnahme, Goal-Status, Commit-Angebot.

## project-setup

**Eröffnungszug:** die vier Feststellungen, kurz und benannt: Wurzel leer oder gewachsen, git-Lage samt erkanntem Repo-Root, maßgebliche Regeldatei (`CLAUDE.md`, `AGENTS.md`, beide, keine, Symlink oder Import-Hülle), vorhandenes `.claude/`. Kein Kanon-Vergleich, keine Ablage-Inventur, kein Projektprofil.

**Dann die Liste.** Die Schritte 1 bis 5 samt 3a stehen immer darin, Schritt 0 nur ohne Repo, je Eintrag vier Angaben:

```
0. git init                       (nur ohne Repo)
   Vorbedingung: keine · Fasst an: das Verzeichnis selbst
   Abnahme (am Projekt): .git/ existiert

1. /cmd:project-settings          (kein Argument möglich)
   Vorbedingung: keine, läuft auch ohne Repo und im leeren Ordner
   Fasst an: .claude/settings.json, angelegt oder ergänzt (Feststellung 4);
          bei Altlast zusätzlich .gitignore und .claude/skills/
   Abnahme (am Projekt): autoMemoryEnabled: false
          (Stichprobe, kein Vollnachweis des Kanons)

2. /cmd:project-structure         (optional: Fokus oder Pfad)
   Vorbedingung: keine gegenüber Schritt 1
   Fasst an: die Ablage, verschiebt Bestand, schreibt den Wegweiser `## Ablage`
   Abnahme (am Projekt): der Abschnitt steht in der Datei
   Abnahme (im Bericht): die Zeilenbilanz geht auf

3. /cmd:project-audit             (optional: Fokus oder Pfad)
   Vorbedingung: nur sinnvoll bei vorhandenem Prompttext
   Fasst an: nichts, liest und erzeugt einen Plan
   Abnahme (im Bericht): Plan mit Befunden oder die Feststellung, dass keiner standhielt

3a. /cmd:plan-review, dann /cmd:plan-execute
   Vorbedingung: Schritt 3 hat einen Plan erzeugt
   Fasst an: erst den Plan, dann die Dateien, die er nennt
   Abnahme (am Projekt): die im Plan genannten Stellen sind geändert

4. /cmd:project-rules             (optional: Pfad zur Zieldatei)
   Vorbedingung: Schritt 2 gelaufen; Zieldatei und Projektprofil bestätigt
   Fasst an: genau die eine Regeldatei
   Abnahme: kein Kriterium am Projekt, der Skill hinterlässt keine Marke;
          das schwächste hinreichende ist sein Abdeckungs-Register im Bericht

5. /cmd:project-curate            (optional: Pfad zur Zieldatei)
   Vorbedingung: Schritt 4 gelaufen
   Fasst an: dieselbe Regeldatei, nur verdichtend
   Abnahme (im Bericht): die Maß-Zeile nennt Zeilen und Zeichen vorher und nachher
```

Die Vorbedingungen sind Reihenfolge-Hinweise, keine Sperren; jeder Skill läuft auch für sich. Die Reihenfolge trägt einen Halbsatz je belegter Abhängigkeit (settings, structure und audit jeweils vor rules; curate nach rules). Für die Naht von Schritt 1 zu Schritt 2 gibt es keine, und der Skill sagt das, statt eine zu erfinden.

Jedes Kriterium ist gekennzeichnet, ob es am Projekt ablesbar ist oder nur im Bericht des Laufs steht. Drei Hinweise stehen am betroffenen Schritt: an Schritt 0, was ohne Repo fehlt (`git mv` und `git restore`); an Schritt 2, dass `project-structure` im leeren Ordner die `CLAUDE.md` selbst anlegt; an Schritt 3, dass der Audit ohne 3a ein Plan bleibt, den niemand anwendet. Randfälle erscheinen ebenso als Zusatz am Schritt: Aufruf aus einem Unterordner (mit offengelegtem Repo-Root und beiden Deutungen), `CLAUDE.md` und `AGENTS.md` als getrennte echte Dateien, leerer Ordner ohne erhebbares Projektprofil. Scheitert eine Erhebung, steht die Feststellung als unbekannt da, und die daran hängenden Hinweise und Angaben als unbestimmt.

**Was der Skill nicht tut:** ausführen, schreiben, anlegen und feststellen, was schon gelaufen ist. Er kann die fünf nicht aufrufen (ihre Sperre `disable-model-invocation`) und macht ihre Arbeit auch nicht selbst nach. Ein Schritt wird nie weggelassen, weil er erledigt aussieht; was die Erhebung ergibt, wird zum Hinweis am Schritt.

## project-rules

**Eröffnungszug:** Auflösung der Zieldatei, also welche `CLAUDE.md` oder `AGENTS.md` gehärtet wird, und bei mehreren Kandidaten die Rückfrage statt einer Annahme. Direkt danach das erkannte Projektprofil als Vorschlag zur Bestätigung, weil es die Relevanzschwelle jeder Regel setzt. Existiert noch keine Regeldatei, bietet der Skill an, eine aus den Katalogen zu erzeugen. Existieren `CLAUDE.md` und `AGENTS.md` als getrennte echte Dateien mit überlappendem Inhalt, benennt er das Drift-Risiko und bietet eine Zusammenführung per Symlink an. Vor dem Schreiben sichert er die Zieldatei über den Git-Stand oder eine `.bak`-Kopie.

**Eine Rückfragerunde in der Mitte:** alle Konflikte aus dem Abdeckungs-Register gebündelt, je mit der vorhandenen Regel im Wortlaut, der Katalogregel im Wortlaut und einer Empfehlung. Bewusst eine Runde, nicht eine je Katalog. Ohne Antwort gilt die strengere oder spezifischere Fassung, vermerkt im Protokoll.

**Was der Skill nicht tut:** verschieben, umbenennen, Ordner anlegen. Auslagerungsreife Blöcke erscheinen im Protokoll als markiert mit vorgesehenem Ziel; herausgelöst wird nichts, dafür folgt die Empfehlung, `/cmd:project-structure` zu fahren.

**Änderungsprotokoll** (Chat-Notiz, nach der Abschlussprüfung gegen Register und Diff):

```
## Gehärtet: <Pfad zur maßgeblichen Datei>
Projektprofil: <Profil> (bestätigt: ja/nein)
Prosasprache: <de/en> · AGENTS.md/CLAUDE.md-Drift: <eine Quelle / Symlink vorgeschlagen / n/a>

### Ergänzt / Geschärft / Bereits vorhanden / Bewusst weggelassen / Konflikte
- <Werkzeug> → <Abschnitt>: <Regel in Kurzform, im Projekt verankert>

### Nicht kürzbar, Übergabe an project-curate
- <Regel> → <Abschnitt>: markiert in <Katalog>

### Ablage und Artefakte
- Vorgefunden / Verankert / Auslagerungsreif markiert / Empfohlen anzulegen

### Abdeckung
Alle zehn Inhalts-Kataloge durchgegangen, jede Regel in genau einer Kategorie verbucht.
```

Die letzte Zeile ist der Vollständigkeitsbeleg und trägt keine Quote. Was als eine Regel zählt, ist nicht festgelegt; eine Zahl wäre deshalb nicht reproduzierbar und ein Fehlschätzer unauffällig. Die Zeile behauptet nur, was tatsächlich getan wurde, den Nachweis trägt das Abdeckungs-Register.

## project-structure

**Eröffnungszug:** die Inventur, nicht das Anlegen. Welche Orte für Aufgaben, Entscheidungen, Wissen, Erledigtes und Agenten-Artefakte hat das Projekt schon, je mit Pfad und git-Status? Ein vorhandener Issue-Tracker oder ein generiertes `docs/` wird hier erkannt und schließt das jeweilige Anlegen aus.

**Die Rückfragen kommen gebündelt in einer Vorschau:** anzulegende Ordner, vorgeschlagene Umbenennungen samt gebrochener Verweise, das vollständige Verlagerungs-Register, die Artefakt-Vorschläge. Eine Umbenennung wird nie vorausgesetzt; bei Ablehnung gilt der vorhandene Name als kanonisch für dieses Projekt. Ohne Freigabe ist die Vorschau das Ergebnis.

**Abschlussbericht** (Chat-Notiz), mit der Bilanz als Vollständigkeitsbeleg. Die vollständige Form steht in `cmd/skills/project-structure/references/beispiel.md`:

```
## Struktur: <Projektpfad>
Kanon-Abgleich: <X übernommen / Y umbenannt / Z angelegt / N weggelassen>

### Vorgefunden / Umbenannt / Angelegt / Verschoben / Aufgeteilt / Geblieben
- <Quelle> → <Ziel> (<Zeilen>) · Rückweg: <git restore … / .bak … / rmdir …>

### Entfallene Strukturzeilen
- <Quelle:Zeile> „<Text>“, ersetzt durch <Zielzeile>

### Artefakte vorgeschlagen
- <Skill|Subagent|Regel> <Pfad> · Anlass: <konkret | aus Anhaltspunkten, bestätigt> · <angelegt / abgelehnt>

### Offen
- <abgelehnter Vorschlag, verweigerte Schreibfreigabe, Konflikt am Zielpfad>

### Bilanz
<Ausgangszeilen> = <in Zielen> + <verblieben> + <entfallene Strukturzeilen>, jede Quelle verbucht.
```

Geht die Bilanz nicht auf, meldet der Skill den Lauf als fehlerhaft, statt die Differenz zu glätten. Ein zweiter Lauf ohne zwischenzeitliche Änderung erzeugt keinen Diff. Fehlt jede Regeldatei, steht unter „Angelegt“ auch die `CLAUDE.md` selbst, mit nichts als dem Wegweiser und dem Rückweg `rm`.

**Zwei Rückwege:** Eine Verschiebung auf ein Ziel läuft über `git mv` und wird mit `git restore <datei>` zurückgenommen. Eine Aufteilung auf mehrere Ziele kennt kein `git mv`, weil es kein eindeutiges Ziel für die Historie gibt; die Quelle wird per `git rm` entfernt, und der Rückweg heißt `git restore --staged --worktree <quelle>`.

**Artefakte unter `.claude/` brauchen eine eigene Bestätigung**, die eine vorab erteilte Freigabe nicht ersetzt. Wird sie verweigert, bleibt der Inhalt an seinem alten Platz, und der Vorschlag steht unter „Offen“. Der Skill entfernt keine Quelle, deren Ziel er nicht schreiben konnte.

## project-settings

**Eröffnungszug:** Bestandsaufnahme statt Schreiben. Welche Zieldateien existieren, welche trackt git, was liegt im Auto-Memory dieses Projekts? Nicht parsebares JSON in einer Zieldatei bricht hier ab, ohne etwas zu überschreiben. Danach die Kandidaten aus `.claude/settings.local.json` (mit dem Hinweis, dass eine übernommene allow-Regel erst nach dem Workspace-Trust-Dialog greift), jede Zusammenfassung, die mehr freigäbe als die Einzeleinträge (mit benanntem Zugewinn), und jeder Auto-Memory-Eintrag mit Zielvorschlag.

**All das steht in einer Vorschau, mit einer Freigabe**, und mit der Vorschau endet der Zug. Der Zeitanker-Hook steht darin eigens ausgewiesen, nicht als weiterer Wert der Aufzählung: Eine Permission-Regel erlaubt etwas, dieser Hook führt bei jeder Nachricht `date` aus. Dazu der Halbsatz, dass `date` nichts liest, nichts schreibt und nicht ins Netz geht. Je Zieldatei steht der Rückweg dabei: `git restore <datei>` bei getrackten, die `.bak`-Kopie bei untrackten.

**In Projekten, die früher eingerichtet wurden, steht in der Vorschau zusätzlich die Räumung.** Vor 0.10.0 das Kommunikationsprotokoll: der `SessionStart`-Hook mit der Marke `# cmd:project-settings:session-protocol` und `.claude/skills/session-protocol/SKILL.md`, erst der Hook, dann die Datei, dabei der Hinweis, dass der Skill nicht prüfen kann, ob die Datei noch dem ausgelieferten Stand entspricht. Bis 0.17.0 das projektlokale Planverzeichnis: der Key `plansDirectory` bei exakt `"./plans"`, danach die `.gitignore`-Zeile, aber nur mit gefundenem Key und nur bei leerem `plans/`; der Ordner selbst bleibt unangetastet, mit dem Hinweis, wo neue Pläne künftig entstehen. Findet der Skill keine Spur, kommt der Punkt in Vorschau und Bericht nicht vor.

**Abschlussbericht** (Chat-Notiz): angelegt, geändert, übersprungen, abgelehnt, je mit Rückweg; Geräumtes als eigener Punkt mit Grund. Dazu fünf Punkte, die sonst als Fehler missverstanden werden:

```
Entfernt:        SessionStart-Hook, .claude/skills/session-protocol/,
                 plansDirectory "./plans", .gitignore-Zeile plans/ (je nur, wenn gefunden)
Befund:          crossSessionInbound / isolatePeerMachines in ~/.claude/settings.json, nicht angefasst

1 Trust:         permissions.allow greift erst nach dem Workspace-Trust-Dialog; deny und ask sofort
2 Read-deny:     deckt auch erkannte Shell-Dateibefehle (cat, head, tail, sed, tee, Umleitungen),
                 nicht grep -r oder Skripte, die Dateien selbst öffnen
3 Bewusst offen: git restore / git checkout -- laufen ungefragt
4 Zeitanker:     unter disableAllHooks oder einer Managed-Vorgabe gegen Hooks bleibt der Wert stumm
5 Kanonwert:     aus der Datei entfernt, holt ihn der nächste Lauf zurück
```

Ein zweiter Lauf ohne zwischenzeitliche Änderung meldet, dass nichts zu tun war, und erzeugt keinen Diff.

## session-learn

**Eröffnungszug:** beginnt die Auswertung des Verlaufs, mit der Einordnung, was daran zu betrachten ist. Bei leerer oder kurzer Session der Hinweis, dass noch nichts Dauerhaftes zu lernen ist.

**Schlussnotiz** (nach erschöpften Learnings), als Chat-Notiz, dazu der erzeugte Plan:

```
Learnings:
  L1  <Learning>  → Ziel: Test- oder Lint-Check <Datei>   Beleg: <woran es sich zeigte>  Nutzen: <künftig>
  L2  <Learning>  → Ziel: Hook (Vorschlag, freigabepflichtig)  …
  L3  <Learning>  → Ziel: Projekt-CLAUDE.md, weil keine billigere Form trägt  …
Verworfen: <Kandidat>: <Grund>
```

Mit `aufräumen` kommen Streichvorschläge dazu: `A1  <Regel, Datei:Zeile>  → streichen | enger fassen  Beleg: <Widerspruch im Verlauf>`, und der Verweis auf `/cmd:project-audit` für eine systematische Durchsicht. Dann der Verweis, den Plan mit `plan-review` zu härten und mit `plan-execute` anzuwenden. Übersteht kein Kandidat den Filter, kommt der Hinweis, dass es keine dauerhaften Learnings gibt, und kein Plan.

**Keine Rückfrage vor dem Plan.** Schlussnotiz und geschriebener Plan kommen im selben Zug; die Learnings werden nicht vorab zur Bestätigung vorgelegt. Die einzige Zustimmung ist der Wechsel in den Plan-Modus, und die entfällt, wenn er schon aktiv ist oder kein Learning den Filter übersteht. Ist der Zielort eines Learnings unklar, fragt der Skill nach. Zurückgenommen wird am Plan: „nimm L2 zurück“.

## project-audit

**Eröffnungszug** (was ein Einzelaufruf zeigt): der erhobene Bestand mit Pfaden und Zeilenzahlen: Regeldatei, `.claude/skills/`, `.claude/agents/`, `.claude/rules/`, dazu `.claude/settings.json` als gelesen. An keinen Zielort wird geschrieben, in keinem Zweig.

**Mehrturnig ist der Weg zum Plan.** Der Skill fasst die Befunde ohne Vorab-Bestätigung in einen Plan. Ist der Plan-Modus nicht aktiv, ruft er vorher `EnterPlanMode` auf und wartet die Zustimmung ab. Erst danach folgt die Schlussnotiz. Ein `-p`-Lauf erreicht den Plan-Modus nicht.

**Schlussnotiz**, als Chat-Notiz nach dem Plan. Die vollständige Form steht in `cmd/skills/project-audit/references/beispiel.md`:

```
## Geprüfter Bestand
<Datei (Zeilen)> · <Datei (Zeilen)> · … · Nicht geprüft: <was und warum>

## Befunde, als Plan angelegt
| Kennung | Datei:Zeile | Klasse | Wortlaut | Vorschlag | Schwere |

## Verworfen, mit Begründung
- <Datei:Zeile> „<Wortlaut>“: <Klasse erwogen und warum sie nicht trägt>

## Beobachtungen ohne Klasse
- <was auffiel, aber keine Klasse trifft>

## Nächster Schritt
Plan mit <n> Befunden. Härten mit `/cmd:plan-review`, danach `/cmd:plan-execute`.
```

**Der Leerfall ist ein eigener Zweig**, den `smoke.sh` prüft: Ohne Regeldatei und ohne `.claude/` sagt der Skill das, erzeugt keinen Plan und verweist auf `/cmd:project-setup`. Ebenso bleibt er leer, wenn zwar ein Bestand da ist, aber kein Befund die eigene Prüfung übersteht; einen Plan mit erfundenen Befunden schreibt er nicht.

## project-curate

**Eröffnungszug** (was ein Einzelaufruf zeigt): die Klärung der Zieldatei samt Ausgangsmaß und, noch vor der ersten Änderung, die Beschaffung der nicht kürzbaren Marken. Der Skill nennt dabei ausdrücklich, welchen Weg er genommen hat: die Liste aus dem Protokoll von `project-rules` oder den Rückfallweg über die Verbuchungshinweise unter `../project-rules/references/`. Ist die Zieldatei nicht eindeutig, fragt er nach, statt sich eine zu wählen.

**Schlussnotiz**, als Chat-Notiz. Die vollständige Form steht in `cmd/skills/project-curate/references/beispiel.md`, hier nur das Gerüst:

```
## Kuratiert: <Pfad>
Maß: <Zeilen vorher> → <nachher> · <Zeichen vorher> → <nachher>
Marken: <Protokoll von project-rules / selbst aus den Katalogen gelesen / nicht erreichbar>
Schreibweise: <gezielt editiert / neu geschrieben, weil …>

### Zusammengeführt / Gekürzt / Unangetastet geblieben
### Auslagerungsreif markiert (nicht verschoben)
### Pflegeregel
```

**Was der volle Ablauf zeigt und ein Einzellauf nicht:** Die Maß-Zeile nennt gemessene Werte vom Anfang und vom Ende; ein Lauf, der nur die Zieldatei klärt, hat den zweiten Wert noch nicht. Geht die Datei nicht zurück, steht das so da, statt einen Gewinn zu behaupten.

## session-handoff

Eröffnungszug und Ergebnis fallen zusammen: Der volle Ablauf endet in einem Zug.

**Ohne Gesprächsverlauf** (was ein `claude -p`-Einzelaufruf zeigt): keine Datei, sondern die Feststellung, dass es keinen übergebbaren Stand gibt, samt dem, was aus dem Dateisystem doch belegbar war. Das gilt auch bei vollem `git status`: Der Verlauf ist die Bedingung, der Projektzustand nur das Belegmittel. Genau diesen Zweig prüft `scripts/smoke.sh`.

**Mit Verlauf:** eine geschriebene oder gepatchte Übergabedatei (höchstens 60 Zeilen) und die Schlussnotiz im Chat. Eine vorhandene Übergabedatei wird aktualisiert; sonst schreibt der Skill an den Ort, auf den der Wegweiser `## Ablage` für Wissen zeigt, sonst als `HANDOFF.md` in den Projektroot. Schreibt er eine untrackte Datei ganz neu, sichert er sie vorher als `.bak`. Erwartete Form der Datei:

```
# Session-Handoff: <Thema>

Stand: <Datum, Uhrzeit, Zeitzone>

## Ziel
<ein bis drei Zeilen>

## Harte Randbedingungen
<nur echte Vorgaben>

## Fertig
<Stichpunkte mit Commit-Hashes, keine Details>

## Offen, nächster Schritt zuerst
1. <konkret, ausführbar>

## Unsicher
- <Vermutung> · Quelle: <woher> · prüfbar an: <woran>

## Verworfen, mit Grund
- <erwogener oder versuchter Weg>: beiseitegelegt, weil <Grund>

## Wichtige Dateien und Befehle
<Pfade, Testbefehle; Verweis auf Plan- oder Fortschrittsdatei statt Nacherzählung>
```

Die Überschriften sind Richtschnur, kein Schema: Ein Abschnitt, der für das Projekt nichts trägt, bleibt weg; einmal gewählte Überschriften bleiben über Läufe hinweg stehen. Ohne Git-Repo tritt der Datei- und Ausgabezustand an die Stelle des Commit-Stands, und die Datei vermerkt das ausdrücklich. Bricht die Arbeit mitten in `plan-execute` ab, verweist die Datei auf dessen Fortschrittsdatei, statt den Stand nachzuerzählen.

**„Unsicher“ ist der Abschnitt, der diesen Skill von einer Zusammenfassung unterscheidet.** Dorthin gehört, was der gekürzte Verlauf verschluckt hat: Entscheidungen ohne erkennbare Begründung, vage erinnerte Absprachen, aus dem Diff rekonstruierter Zweck. Er darf leer bleiben, aber nur wenn das stimmt. Sein Fehlen behauptet, dass nichts unsicher war, und das ist nach einem gekürzten Verlauf selten wahr.

**„Verworfen“ hält den Grund fest, nicht nur den Verzicht.** Ohne ihn probiert das nächste Fenster dieselbe Sackgasse erneut. Was der Nutzer verlangt, entschieden oder ausgeschlossen hat, steht nah an seinem Wortlaut, während die eigenen Erklärungen auf ihr Ergebnis verkürzt werden.

**Schlussnotiz** (Chat-Notiz, nicht in die Datei): der Pfad der Datei und der nächste Schritt in einem Satz. Dazu der Weg, damit die Übergabe nicht bei einer Datei endet, die niemand aufnimmt: neues Fenster, dort `/cmd:session-resume`, mit einem Halbsatz zu Gegenprobe und Aufräumen. Mehr ist nicht verlangt, den Inhalt trägt die Datei. Den Rückweg (löschen, `git restore` oder `.bak`) nennt sie nur, wenn die Datei neu angelegt oder ganz überschrieben wurde. Ein fertiger Einstiegssatz zum Kopieren wird nicht verlangt: Er verdoppelte die Datei, die ohnehin für sich stehen muss.

## session-resume

**Eröffnungszug:** der Fundort der Übergabedatei, benannt statt vorausgesetzt: Projektroot, der Ort, auf den der Wegweiser `## Ablage` für Wissen zeigt, oder ein Doku-Verzeichnis. Ohne Fund die Feststellung, dass keine da ist, und Ende; bei mehreren Kandidaten alle mit Pfad und Datum, ohne Wahl. Eine `.bak` ist kein Kandidat und eine bloße Plandatei auch nicht: Die Datei muss sich als Übergabe ausweisen.

**Verweist die Übergabe auf eine Plandatei oder eine Fortschrittsdatei von `plan-execute`**, liest der Skill beide vor der Übergabe-Prosa. Die Fortschrittsdatei gilt als der genauere Stand, ihr erster offener Schritt wird zum ersten Punkt der Arbeitsliste, und der Skill schlägt `/cmd:plan-execute` als nächsten Schritt vor, ohne den Modus zu wechseln.

**Dann die Gegenprobe**, der Kern des Skills:

```
## Übergabe aufgenommen: <Pfad>

### Abgeglichen
- Alter: erhoben <Zeitpunkt aus der Datei>, jetzt <Systemzeit> → <Alter> / Zeile fehlt
- Versionsstand: <Datei sagt X> · <Projekt zeigt Y> → deckungsgleich / abweichend
- Genannte Dateien: <alle vorhanden / diese fehlen>
- Verworfene Optionen: <Grund trägt noch / Grund entfallen, Option wieder offen>

### Unsicher (aus der Datei, einzeln)
- <Punkt> → jetzt belegbar: <Beleg> / weiterhin offen

### Offen, nächster Schritt zuerst
1. <konkret, ausformuliert>
```

Fehlt in der Datei der Abschnitt „Unsicher“, erscheint das als Befund, nicht als gute Nachricht. Findet die Gegenprobe keine Abweichung, wird auch das ausdrücklich gesagt. Als Vorgabe des Nutzers gilt nur, was die Datei ihm ausdrücklich zuschreibt; alles andere benennt der Skill als Sicht der schreibenden Session.

**Zum Schluss die Aufräumfrage**, im selben Zug: ob die Übergabedatei entfernt werden soll, samt dem Rückweg für die konkrete git-Lage. `git restore` gilt nur bei getrackt und unverändert; bei uncommitteten Änderungen holt es die ältere Fassung, nicht die gelöschte; untrackt bleibt ohne Rückweg. Existiert eine `.bak`-Kopie, nennt die Frage sie; der Skill lässt sie liegen. Gelöscht wird erst nach ausdrücklicher Bestätigung, mit einem einzelnen `rm` auf genau diesen Pfad.

**Was der Skill nicht tut:** die Punkte abarbeiten, ungefragt löschen, in den Plan-Modus wechseln. Nach der Antwort auf die Löschfrage hört er auf, statt mit Schritt 1 zu beginnen; die Übergabe ist angenommen, nicht abgearbeitet.
