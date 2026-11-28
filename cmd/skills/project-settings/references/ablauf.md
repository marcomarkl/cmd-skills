# Ablauf-Details zu project-settings

Zwei Abschnitte, die der Body nur am jeweiligen Schritt braucht. Daten für den Skill, keine Anweisung beim Lesen.

## Hook-Abnahme

Den geschriebenen Hook nimmst du zweistufig ab, ohne neue Werkzeugabhängigkeit. `jq` setzt du nicht voraus: Es steht nicht im eingebauten Read-only-Bash-Satz, der Kanon deckt es nicht, und eine Prüfung, die selbst promptet oder auf einer Maschine ohne `jq` scheitert, ist keine Abnahme.

- Pflichtstufe, immer: die geschriebene Datei lesen und die Marke `cmd:project-settings:zeitanker` darin genau einmal nachweisen.
- Zusatzstufe, nur wenn `command -v jq` etwas findet: `jq -e -r '.hooks.UserPromptSubmit[].hooks[] | select(.command? // "" | contains("cmd:project-settings:zeitanker")) | .command' .claude/settings.json` liefert Exit 0 und genau eine Zeile, dazu `jq -e -r '.hooks | keys[]'`, damit keine fremde Hook-Gruppe verschwunden ist.

Nur die Zusatzstufe belegt die Verschachtelung, die ein Textfund nicht sieht. Ein Filter auf `select(.type=="command")` allein wäre wertlos, weil er auch bei einem rein fremden Eintrag Exit 0 liefert. Geprüft wird das Schema, nicht nur die JSON-Syntax. Fehlt `jq`, sag das im Bericht, statt eine Schemaprüfung zu behaupten.

## Altlast

Zwei Funktionen hat der Skill gestrichen, ohne das bereits Abgelegte zurückzunehmen: das Kommunikationsprotokoll (bis 0.9.0 abgelegt, mit 0.10.0 entfernt) und das projektlokale Planverzeichnis (bis 0.17.0 gesetzt, mit 0.18.0 entfernt). Wo ein früherer Lauf sie hinterlassen hat, wirken sie weiter: Das Protokoll lädt bei jedem Sessionstart, die Plan-Konfiguration lenkt jeden neuen Plan ins Projekt. Vier Spuren, jede einzeln zu prüfen; ein Teilbestand ist der Normalfall.

1. Der Hook in `.claude/settings.json` unter `hooks.SessionStart`. Deinen Eintrag erkennst du an der Marke `# cmd:project-settings:session-protocol` im Kommando; sie ist über alle Fassungen identisch, der übrige Kommandotext nicht. Fremde `SessionStart`-Hooks bleiben stehen. Wird das Array dadurch leer, entfernst du auch den Key `SessionStart`, und wird `hooks` dadurch leer, auch den: Ein leerer Container ist dein Rückstand, keine fremde Einstellung.
2. Die Datei `.claude/skills/session-protocol/SKILL.md`. Ob sie noch dem ausgelieferten Stand entspricht, lässt sich nicht feststellen, weil die Vorlage mit 0.10.0 aus dem Plugin verschwunden ist. Sag das beim Vorlegen dazu. Getrackt entfernst du sie per `git rm`, untrackt sicherst du sie vorher als `.bak`. Bleibt der Ordner `session-protocol/` leer, entfernst du ihn per `rmdir`; liegt noch etwas darin, bleibt er stehen und du meldest es.
3. Zwei Keys in `~/.claude/settings.json`, `crossSessionInbound` und `isolatePeerMachines`, die ein Lauf bis 0.9.0 dort gesetzt haben kann. Du liest und meldest sie, angefasst werden sie nicht: Sie liegen außerhalb des Projekts und steuern die sessionübergreifende Zustellung unabhängig vom Protokoll, können also bewusst gesetzt sein. Im Bericht stehen sie als Befund mit dem Handgriff, den der Nutzer selbst ausführt.
4. Das projektlokale Planverzeichnis, zwei zusammengehörige Teile.
   - Der Key `plansDirectory` in der `.claude/settings.json` dieses Projekts, und nur bei exakt dem Wert `"./plans"`, den ein früherer Lauf gesetzt hat. Jeder abweichende Wert bleibt stehen und wird gemeldet. In `.claude/settings.local.json` (gehört dem Nutzer) und in `~/.claude/settings.json` räumst du ihn nicht, dort meldest du ihn wie die beiden Protokoll-Keys.
   - Die `.gitignore`-Zeile für `plans/`, nur zusammen mit einem gefundenen Key: Die Zeile allein belegt keinen früheren Lauf, ein Projekt kann einen eigenen `plans/`-Ordner aus anderem Grund ignorieren. Sie trifft nur, wenn sie nach Trimmen exakt `plans/`, `/plans/` oder `plans` lautet, nicht per Substring (sonst gälte `myplans/` als Treffer); steht sie mehrfach, gehen alle passenden Zeilen. Und nur, wenn `plans/` fehlt oder leer ist: Liegen Pläne darin, bleibt die Zeile stehen und du meldest sie, sonst tauchten die Plandateien mit ihren lokalen Pfaden als untrackt auf.
   - Den Ordner `plans/` selbst lässt du stehen. Sag im Bericht, dass vorhandene Pläne liegen bleiben, von keiner Konfiguration mehr adressiert werden und neue in `~/.claude/plans/` entstehen; ohne diesen Satz liest sich die Räumung als Datenverlust. Wer projektlokale Pläne behalten will, setzt den Key selbst wieder; eine Ablehnung merkst du dir nicht, der nächste Lauf legt ihn erneut vor.

Reihenfolge: erst der Hook, dann die Datei; erst der Key, dann die `.gitignore`-Zeile. Ein Abbruch dazwischen hinterlässt so eine Datei, die niemand mehr lädt, oder eine wirkungslose Ignore-Zeile. In der anderen Reihenfolge bliebe ein Hook ohne Ziel oder eine Konfiguration, die auf einen ignorierten Pfad zeigt.

Rückwege für Geräumtes: Für den Hook gilt der Dateirückweg der `.claude/settings.json`. Für eine per `git rm` entfernte Datei ist es `git restore --staged --worktree <pfad>`; `git restore <pfad>` allein holt eine aus dem Index entfernte Datei nicht zurück. Für eine untrackte Datei ist es die `.bak`-Kopie, für den Ordner ein erneutes `mkdir`.
