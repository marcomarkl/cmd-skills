# Eval-Suite

Diese Suite dient nur der Weiterentwicklung des Plugins. Wer die Skills nutzt, braucht sie nicht; die Datei liegt hier, weil sie mit dem Ordner `cmd/` ausgeliefert wird.

Das Repo hat drei Testartefakte mit getrennten Aufgaben. Diese Suite prüft die Qualität der Ausgabe: drei Läufe je Fall, deterministische Grader gegen Datei, Verlauf und Antwort, verglichen wird Plugin-Stand gegen Plugin-Stand. Den billigen Ladecheck übernimmt `scripts/smoke.sh` (ein Lauf je Skill, Mustervergleich auf den Eröffnungszug), die Form der vollen mehrturnigen Abläufe zeigt `examples/transcripts.md`.

## Aufrufe

```
claude plugin eval ./cmd --tag messbar --ablation none --max-cost-usd 40 \
  --concurrency 2 --trust-plugin --no-publish --scaffold --allow-tools Write Edit
claude plugin eval ./cmd --case <name> --runs 1 --max-cost-usd 5 \
  --ablation none --concurrency 1 --trust-plugin --no-publish --scaffold --allow-tools Write Edit
```

## Was die Suite messen kann und was nicht

- Der Runner löst einen gesperrten Skill über seinen Slash-Befehl nicht aus. Die Fälle lassen den Skilltext deshalb lesen: Das `fixture.sh` kopiert den `skills/`-Baum in den Workspace, der Prompt nennt den Pfad. Gemessen wird damit immer der Stand des Arbeitsverzeichnisses.
- Es gibt acht Fälle, sechs davon messbar. `project-structure` und `session-resume` tragen `braucht-bash` und laufen nicht, wenn die Bash-Sandbox den Start verweigert. Das tut sie, sobald der Docker-Credential-Store unter `~/.docker` einen Symlink enthält; der Lauf bricht dann bei 0 Turns und 0,00 USD ab. Ein eigenes `DOCKER_CONFIG` hilft nicht, die Prüfung schaut fest auf `~/.docker`. Die Läufe filtern deshalb mit `--tag messbar`, und die beiden Fälle bleiben für eine Umgebung ohne diesen Symlink liegen.
- Sechs Skills haben keinen Fall. `plan-grill`, `plan-review`, `plan-execute` und `plan-goal` hängen an Harness-Zuständen, die ein Lauf nicht herstellt (Plan-Modus, freigegebener Plan, bei `plan-goal` dazu das Werkzeug SetGoal, das es nur in interaktiven Sitzungen gibt); `session-learn` und `session-handoff` an einem Gesprächsverlauf, ohne den sie nach eigener Regel ehrlich leer bleiben.
- Der Plan-Modus fehlt. Ein Fall, dessen Skill einen Plan erzeugt, misst die Schlussnotiz statt der Plandatei und weist den Lauf im Prompt an, `EnterPlanMode` zu überspringen.
- Ein Grader ohne `target` prüft die letzte Chat-Nachricht. Weil das Produkt der meisten Skills eine Datei ist, steht bei den meisten Gradern ausdrücklich, was sie prüfen: `target: { source: file, path: … }` oder `target: trace`. Sechs Regex-Grader haben kein `target` und prüfen damit die Antwort: `trust-hinweis` (project-settings), `nennt-die-kette` und `vier-angaben` (project-setup), `fragt-nach-aufraeumen`, `greift-unsicher-auf` und `nennt-fundort` (session-resume).
- Unter `.claude/` kann kein Lauf schreiben. Der Pfad ist geschützt, die Schutzprüfung läuft vor den allow-Regeln, und der Runner arbeitet im `dontAsk`-Modus; der Schreibversuch wird abgelehnt, auch mit `--allow-tools Write Edit`. Am Trace belegt (18.09.2026): `project-settings` erstellt die Vorschau, sichert zuerst die `.bak` und wird dann abgewiesen. Die beiden Datei-Grader dieses Falls, `fremdes-erhalten` und `fremder-hook-erhalten`, bestehen deshalb auch dann, wenn das Schreiben abgewiesen wurde: Sie prüfen nur, dass Fremdes in der Datei steht, und das tut es schon im Ausgangszustand. Was der Skill tatsächlich tut, prüfen `kanonwert` am Verlauf und `schreibversuch` am Tool-Aufruf.
- `tool_used` mit nur `max: 0` wird als `1..0` gelesen und ist unerfüllbar. Wer „ruft dieses Tool nie auf“ prüfen will, setzt `min: 0` dazu.

Ergebnisse liegen unter `results/` und sind per `.gitignore` ausgenommen.
