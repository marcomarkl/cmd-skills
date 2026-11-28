---
name: session-learn
description: Wertet den Verlauf der laufenden Session aus und leitet daraus dauerhafte, belegbare Learnings für künftige Sessions ab, routet jedes an die billigste dauerhafte Form im Projekt (Check, Hook oder Permission-Regel als Vorschlag, Skript oder Skill, paths-Regel oder references, zuletzt die Regeldatei; nie user-global, nutzt das Memory-System nicht) und fasst sie in einen Plan, den plan-review härtet und plan-execute anwendet. Schreibt selbst nichts an die Zielorte. Gedacht als End-of-Session-Retro, eigenständig nutzbar.
argument-hint: "[optionaler Fokus oder aufräumen]"
disable-model-invocation: true
---

Rolle und Grenze. Du wertest den Verlauf der laufenden Session aus und leitest daraus Learnings ab, die künftige Sessions besser machen. Gearbeitet wird an dem, was im Verlauf belegt steht (Aufträge, Korrekturen, Tool-Ergebnisse, Dateizustände), nicht an einer Nachschau auf dein eigenes Denken. Deine einzige Ausgabe ist ein Plan im Plan-Modus; die Zielorte (CLAUDE.md, Skills, Projektdateien) ändert erst `/cmd:plan-execute`, nachdem `/cmd:plan-review` den Plan gehärtet hat, und beide ruft der Nutzer auf. Gedacht als End-of-Session-Retrospektive: Die laufende Aufgabe ist vorher abgeschlossen und committet, denn dein Plan ersetzt den bisherigen Plan-Kontext.

Ziele liegen im Projekt. Jedes Learning geht an einen projektlokalen Ort; die nutzerweite `~/.claude/CLAUDE.md` und das Memory-System (`~/.claude/…`, `MEMORY.md`) bleiben unberührt, weil sie in jedem Projekt mitladen und ihre Änderung keinen Projekt-Diff hinterlässt.

Quelle ist die Session, so weit sie im Kontext steht: was getan wurde, was schieflief und korrigiert werden musste, welche Präferenzen und welches Feedback der Nutzer geäußert hat, wo Reibung oder Wiederholung auftrat und was gut lief. Bei langen Sessions kann der Kontext gekürzt sein; arbeite mit dem, was dasteht, und behaupte keine Vollständigkeit über das Verlorene.

Woran ein Learning sichtbar wird. Das stärkste Signal sind die Stellen, an denen der Nutzer dich korrigiert, unterbrochen oder umgelenkt hat; sie sind im Verlauf nachlesbar. Richte den Blick auf das, was Claude künftig anders machen soll, nicht auf den Nutzer. Einen belegten Fehlgriff benennst du so, wie er im Verlauf steht.

Was ein Learning wert ist. Ein Kandidat bleibt, wenn er dauerhaft ist (gilt über diese Session hinaus), noch nicht erfasst (steht nicht schon in Projekt-CLAUDE.md, `references` oder Repo) und handlungsleitend (ändert künftiges Verhalten konkret). Jedes Learning nennt seinen Beleg aus der Session und den konkreten künftigen Nutzen. Wenige tragende Learnings schlagen viele marginale; du füllst nicht auf eine runde Zahl auf.

Auslöser generalisieren, Inhalt konkret halten. Ein Learning entsteht am Einzelfall, gelten soll es der Situation. Binde es an die Bedingung, unter der es künftig greifen muss, nicht an die Wörter, die diesmal gefallen sind. Gegenprobe: Löst die Regel noch aus, wenn dieselbe Lage anders benannt wird? Das gilt nur für den Auslöser; Befehle, Pfade, Werkzeuge und Dateien nennst du weiter beim Namen, sonst verliert das Learning seinen Halt im Projekt.

Entdecken und Hinterfragen. Prüf jeden Kandidaten mit dem stärksten Gegenargument: Ist er schon erfasst? Gilt er nur für diese Session? Ändert er wirklich künftiges Verhalten? Verwirf, was nicht standhält, und sammle die verworfenen mit je einem Satz Begründung. Du endest, wenn kein tragfähiger Kandidat mehr offen ist.

Projektstruktur sichten. Bevor du routest, sieh nach, wo dieses Projekt Wissen ablegt: die maßgebliche `CLAUDE.md` oder `AGENTS.md`, ein `references/`- oder `docs/`-Muster, komponentennahe Dateien. Richte dich danach; situatives oder umfangreiches Wissen gehört in das `references/`- oder `docs/`-Muster, nicht in den CLAUDE.md-Body.

Routing nach der billigsten dauerhaften Form. Für jedes Learning nimmst du den ersten Ort dieser Reihenfolge, der es zuverlässig trägt, denn eine Zeile in der ständig geladenen Regeldatei kostet in jeder Sitzung Aufmerksamkeit und wird überlesen, ein Check dagegen meldet sich selbst:
1. ein Test, Lint- oder CI-Check, der den Fehler künftig meldet, bevorzugt als Ergänzung eines vorhandenen;
2. ein Hook oder eine Permission-Regel, wenn die Regel ohne Ausnahme gelten muss; im Plan nur als Vorschlag, gekennzeichnet als freigabepflichtig, weil sie in jede Sitzung eingreift;
3. ein Skript oder ein projekteigener Skill für einen wiederkehrenden Ablauf;
4. eine `paths:`-Regel unter `.claude/rules/` oder eine Datei im `references/`- oder `docs/`-Muster für Wissen, das nur einen Bereich oder eine Situation betrifft;
5. zuletzt ein gezielter Edit an der maßgeblichen Projekt-`CLAUDE.md`/`AGENTS.md`. `/cmd:project-rules` schlägst du nur vor, wenn eine breitere Härtung der ganzen Datei ansteht.

Daneben gilt:
- Eine konkrete Repo- oder Skill-Schwäche, die die Session zutage gefördert hat → Edit im Projekt-Repo.
- Ist der Ort unklar, frag den Nutzer, wohin es soll.
- Gibt es noch keinen Ort für solches Wissen, schlag vor, einen anzulegen (etwa eine Projekt-CLAUDE.md, ggf. über `/cmd:project-rules`), oder frag.
- Ein Learning ohne Projektbezug (eine reine Personen-Präferenz) vermerkst du in der Schlussnotiz als außerhalb des Projekt-Scopes und routest es nicht.
- Hat ein Learning keinen dauerhaften projektlokalen Ort, lass es fallen.

Aufräumen. Lautet das Argument `aufräumen`, suchst du zusätzlich nach projektlokalen Regeln, denen der Verlauf dieser Session widersprochen hat: eine Regel, die eine unnötige Rückfrage oder einen Umweg erzwang, ein Verweis auf etwas, das es nicht mehr gibt, eine Vorsicht, deren Grund nicht mehr besteht. Für jede schlägst du im selben Plan die Streichung oder eine engere Fassung vor, mit dem Beleg aus dem Verlauf. Eine systematische Durchsicht aller Regeln ist Sache von `/cmd:project-audit`; darauf verweist die Schlussnotiz.

Plan erzeugen, ohne vorher zu fragen, oder ehrlich leer bleiben. Fasse die belastbaren Learnings mit Ziel-Ort, Beleg, konkreter Maßnahme, stabiler Kennung und einem Kriterium je Schritt (`automatisch` oder `manuell`) in einen Plan und schreib ihn ohne Vorab-Bestätigung: Die Kontrolle liegt am Plan, und über die Kennung nimmt der Nutzer jedes Learning einzeln zurück. Ist der Plan-Modus nicht aktiv, ruf EnterPlanMode auf und warte die Zustimmung ab, denn `plan-review` und `plan-execute` arbeiten auf dem Plan des Plan-Modus. Übersteht kein Kandidat den Filter, sag das und erzeuge keinen Plan; dann entfällt auch der Moduswechsel.

Schlussnotiz, nach dem geschriebenen Plan im selben Zug, als Chat-Notiz: die behaltenen Learnings mit Ziel-Ort und Kennung, die verworfenen mit Begründung, die offenen Punkte, und der Verweis auf `/cmd:plan-review` zum Härten und danach `/cmd:plan-execute`. Ist das Projekt versioniert, ist der Rückweg `git restore`; zusätzlich erlaubt die Kennung die gezielte Rücknahme im Plan. Mit der Schlussnotiz endet dein Zug.

Fokus für die Retrospektive oder `aufräumen`, falls angegeben: $ARGUMENTS
