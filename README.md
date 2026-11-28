# cmd-skills

Dreizehn Skills für Claude Code in drei Familien: **Planen** (klären, reviewen, umsetzen, unter einem Goal umsetzen), **Projekt einrichten** (lotsen, Settings, Ablage, prüfen, härten, kuratieren) und **Session** (lernen, übergeben, wiederaufnehmen). Dazu kommt der Marketplace, über den sich das Plugin `cmd` installieren lässt.

Das Toolkit ist für meine eigene Arbeitsweise gebaut und öffentlich geteilt. Wer ähnlich arbeitet, kann es direkt nutzen oder als Vorlage nehmen. An einer Stelle ist es ausdrücklich persönlich: Der Permission-Kanon von `project-settings` ist eine Entscheidung für meine Maschine (siehe unten).

Die Skills sind **deutschsprachige Prompts**. Sie steuern Claude auf Deutsch, und auch ihre Referenzdateien und Ausgaben sind deutsch. Wer eine englische Fassung braucht, muss die Skills samt `references/` übersetzen.

## Voraussetzungen

- Claude Code. Für die Installation über claude.ai ab Version 2.1.273, für die Installation in einem Schritt ab 2.1.275 (in der Sitzung) oder 2.1.292 (in der Shell).
- git im Projekt wird empfohlen. Ohne Repo verschiebt `project-structure` nicht per `git mv`, und `git restore` fällt als Rückweg weg; die Skills sichern dann vorher als `.bak`.
- Eine POSIX-Shell mit `date` für den Zeitanker-Hook, den `project-settings` einrichtet. Unter Windows und Linux ist er nicht geprüft; unter PowerShell ist `date` ein anderes Kommando. `jq` ist optional und dient nur dazu, den geschriebenen Hook zu prüfen.

## Installation

Es gibt zwei Wege. Nutze einen davon, nicht beide: Sind beide aktiv, lädt Claude Code die lokal installierte Kopie, und die über claude.ai synchronisierte gilt als nicht geladen. Wer wechselt, entfernt die andere.

### Über claude.ai

1. Auf claude.ai **Customize > Plugins** öffnen, dann **Add > Add marketplace** und `marcomarkl/cmd-skills` eintragen.
2. Das Plugin `cmd` hinzufügen.

Claude Code lädt das Plugin danach als `cmd@synced`, in jeder Sitzung, in der du mit diesem claude.ai-Konto angemeldet bist. Im Tab **Installed** von `/plugin` steht es mit der Quelle `synced`. Nicht synchronisiert wird in Sitzungen mit API-Key oder mit `ANTHROPIC_AUTH_TOKEN`, `CLAUDE_CODE_OAUTH_TOKEN` oder `apiKeyHelper`, unter `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`, mit `--bare` oder `--safe-mode` und mit `--setting-sources` ohne `user`. Auf Team- und Enterprise-Plänen bestimmt ein Owner, ob Mitglieder eigene Marketplaces hinzufügen dürfen.

Neue Fassungen holst du auf claude.ai beim Marketplace mit **Check for updates**, oder du schaltest dort **Sync automatically** ein. Ob claude.ai eine Änderung ohne neue Versionsnummer übernimmt, ist nicht belegt; dieses Repo erhöht die Nummer bei jeder Änderung.

Entfernen: auf claude.ai im Menü des Plugins **Remove**. Nur in Claude Code abschalten geht mit `claude plugin disable cmd@synced`.

### Über die Kommandozeile

In einem Schritt, der Marketplace wird dabei mit angelegt:

```bash
claude plugin install cmd --marketplace marcomarkl/cmd-skills
```

In der Sitzung lautet derselbe Befehl `/plugin install cmd --marketplace marcomarkl/cmd-skills`; dort fragt Claude Code vor dem Anlegen des Marketplace nach. In zwei Schritten geht es auch:

```bash
claude plugin marketplace add marcomarkl/cmd-skills
claude plugin install cmd@marco-markl
```

Bei der Kurzform `owner/repo` prüft Claude Code zuerst, ob SSH zu GitHub funktioniert, und klont dann per SSH, sonst per HTTPS. Wer HTTPS erzwingen will, setzt vorher:

```bash
export CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1
```

Aktualisieren geht in der Shell mit zwei Befehlen, in `/plugin` mit **Update marketplace** in einem:

```bash
claude plugin marketplace update marco-markl   # Marketplace holen
claude plugin update cmd@marco-markl           # installierte Version anheben
```

Danach `/reload-plugins` oder eine neue Sitzung. Das automatische Update ist für Marketplaces wie diesen standardmäßig aus.

Entfernen:

```bash
claude plugin uninstall cmd@marco-markl        # nur das Plugin
claude plugin marketplace remove marco-markl   # Marketplace samt seinen Plugins
```

## Wo die Skills laufen

Die Skills sind für Claude Code geschrieben. Laut Doku laden die Skills eines Plugins auch im claude.ai-Chat und in Cowork. Sie setzen aber Werkzeuge von Claude Code voraus, etwa den Plan-Modus, Dateizugriff, git und die Projekt-Settings, und sind dort nicht geprüft.

## Die Skills

Alle werden mit dem Präfix `/cmd:` aufgerufen und laden nur auf deinen Aufruf hin, nie von selbst.

| Aufruf | Kurz | Wann |
|---|---|---|
| `/cmd:plan-grill [vorhaben]` | Interviewt dich zum Vorhaben, klärt die Entscheidungen (tragende einzeln, unabhängige als Runde) und legt sie als Plan an | am Anfang, wenn das Vorhaben unscharf ist |
| `/cmd:plan-review [fokus]` | Reviewt den Plan in wechselnden Blickwinkeln und arbeitet die Befunde ein | sobald ein Plan steht |
| `/cmd:plan-execute [hinweis]` | Verlässt den Plan-Modus, setzt den Plan um und prüft jeden Schritt an einem beobachtbaren Kriterium | nach dem Review |
| `/cmd:plan-goal [hinweis]` | Setzt den Plan statt `plan-execute` unter einem `/goal` um, bis vor Schritte, die nur du erledigen kannst; rät ab, wenn sich das Ende nicht mit Befehlen prüfen lässt | nach dem Review, für lange Läufe ohne dich |
| `/cmd:project-setup` | Gibt die geordnete Aufrufliste aus (Schritt 0 `git init` nur ohne Repo, die fünf Einrichtungs-Skills, Schritt 3a `plan-review` und `plan-execute` nach dem Audit), je Schritt mit Aufruf, Vorbedingung, angefasstem Bereich und Abnahmekriterium; richtet selbst nichts ein | vor der Einrichtung eines Projekts |
| `/cmd:project-settings` | Setzt die `.claude/settings.json` auf einen festen Kanon samt Zeitanker-Hook und holt Auto-Memory-Einträge ins Projekt | beim Einrichten eines Projekts |
| `/cmd:project-structure [fokus oder pfad]` | Bringt die Ablage auf einen belegten Kanon und schlägt projekteigene Skills, Subagents und Regeln vor | wenn die `CLAUDE.md` zuwächst |
| `/cmd:project-audit [fokus oder pfad]` | Prüft den projekteigenen Prompttext gegen die Prompting-Leitfäden und legt veraltetes Über-Prompting als Plan zur Entfernung vor | vor `project-rules` und für Projekte, die früher schon gehärtet wurden |
| `/cmd:project-rules [pfad]` | Härtet eine `CLAUDE.md` oder `AGENTS.md` mit zehn Disziplin-Katalogen | wenn die Projektregeln Pflege brauchen |
| `/cmd:project-curate [pfad]` | Kuratiert die gehärtete Datei ohne Bedeutungsverlust | direkt nach `project-rules` |
| `/cmd:session-learn [fokus oder aufräumen]` | Wertet die Session aus und macht Learnings zu einem Plan, bevorzugt als Check statt als Regelzeile | am Ende einer Session |
| `/cmd:session-handoff [fokus]` | Verdichtet den Arbeitsstand in eine kurze Übergabedatei fürs nächste Fenster | wenn der Kontext knapp wird |
| `/cmd:session-resume [pfad]` | Nimmt die Übergabedatei auf, prüft sie gegen das Projekt und räumt sie nach Bestätigung weg | im neuen Fenster danach |

Die vollständige Referenz je Skill mit allen Aufrufvarianten, Vorbedingungen, Freigaben und Randfällen steht in [`cmd/README.md`](cmd/README.md).

## Was die Skills an deinem Projekt ändern

| Skill | Schreibt, ändert oder löscht | Freigabe |
|---|---|---|
| `plan-grill` | nur die Plandatei im Plan-Modus | nach Bestätigung der Schlussnotiz |
| `plan-review` | die Plandatei | keine eigene |
| `plan-execute` | was der Plan vorsieht; bei großen Plänen eine Fortschrittsdatei (`PLAN-FORTSCHRITT.md` oder am Ablage-Ort), die nicht in den Commit gehört | Freigabe des Plans; committet nicht ungefragt |
| `plan-goal` | was der Plan bis zum ersten Schritt vorsieht, den nur du erledigen kannst; immer eine Fortschrittsdatei wie bei `plan-execute`; setzt ein Sitzungsziel mit `/goal` | Freigabe des Plans, auf dem Weg über das Werkzeug SetGoal zusätzlich ein Dialog; committet nicht ungefragt |
| `project-setup` | nichts | keine |
| `project-settings` | `.claude/settings.json` (Permissions, Hook); übernommene Auto-Memory-Einträge in die `CLAUDE.md` oder eine Repo-Datei; außerhalb des Projekts verschiebt es diese Einträge im Memory-Verzeichnis nach `imported/`; entfernt Altlasten früherer Fassungen | eine gesammelte Vorschau |
| `project-structure` | verschiebt und benennt Dateien um (`git mv`, bei Aufteilung `git rm`), legt Ordner an, schreibt den Abschnitt `## Ablage` in die Regeldatei und legt eine `CLAUDE.md` an, wenn weder `CLAUDE.md` noch `AGENTS.md` existiert; vorgeschlagene Artefakte legt es nach Freigabe unter `.claude/` an | eine gesammelte Vorschau, für `.claude/` zusätzlich eine eigene Bestätigung |
| `project-audit` | nur einen Plan | Wechsel in den Plan-Modus |
| `project-rules` | genau eine Regeldatei, auf Angebot auch eine neue; sichert vorher | Zieldatei und Projektprofil bestätigen, Konflikte in einer Runde |
| `project-curate` | dieselbe Regeldatei, verdichtend; sichert vorher | keine eigene |
| `session-learn` | nur einen Plan | Wechsel in den Plan-Modus |
| `session-handoff` | eine Übergabedatei | keine, der Aufruf ist die Freigabe |
| `session-resume` | löscht die Übergabedatei | ausdrückliche Bestätigung |

`plan-execute` zielt auf den **Auto mode** von Claude Code. Laut Doku senkt der Auto mode die Zahl der Rückfragen, garantiert aber keine Sicherheit. Ohne ihn läuft der Skill ebenfalls, dann mit den üblichen Rückfragen. Details stehen in [`cmd/README.md`](cmd/README.md) unter „Voraussetzungen für `plan-execute`“. `plan-goal` braucht dazu `/goal`, also einen vertrauenswürdigen Workspace und keine gesperrten Hooks; siehe dort „Voraussetzungen für `plan-goal`“.

`project-settings` schreibt **Permission-Regeln**, darunter ein weit gefasstes `Read(//**)` mit einer deny-Liste für Schlüssel und Zugangsdaten. Dieser Kanon ist eine Entscheidung für meine Maschine und mein Arbeitsprofil, keine allgemeine Empfehlung. Lies [`permission-kanon.md`](cmd/skills/project-settings/references/permission-kanon.md), bevor du ihn übernimmst; dort steht zu jeder Regel, was sie leistet und was nicht.

Derselbe Skill richtet einen **Hook** ein. Eine Permission-Regel erlaubt etwas, ein Hook führt etwas aus, hier `date` bei jeder Nachricht in diesem Projekt. Er gibt dem Modell Datum und Uhrzeit des Rechners, liest nichts, schreibt nichts und geht nicht ins Netz. Wer ihn nicht will, nimmt ihn aus dem Kanon, bevor er den Skill laufen lässt, denn aus der Datei entfernt holt ihn der nächste Lauf zurück.

In Projekten, die mit älteren Fassungen eingerichtet wurden, räumt `project-settings` deren Reste weg. Was genau, steht in [`cmd/README.md`](cmd/README.md) unter „Wenn dein Projekt schon einmal gehärtet wurde“.

## Modell

Die Skills sind für Claude Opus 5.5 und Claude Fable 5.2 ausgelegt; die messbaren Fälle der Eval-Suite sind auf beiden gemessen (Stand 0.25.0), für `plan-goal` gibt es keinen Fall. Kein Skill setzt ein Modell; sie laufen mit der Einstellung deiner Sitzung. Für andere Modelle liegt keine Messung vor. Die Zahlen stehen in [`DESIGN.md`](DESIGN.md).

## Repo klonen und mitentwickeln

Wer das Repo in Claude Code öffnet, bekommt die committete `.claude/settings.json` mit:

- zwei Hooks: einen `PostToolUse`-Hook, der nach Änderungen unter `cmd/skills/` daran erinnert, die Version zu prüfen (er braucht `jq`), und den Zeitanker als `UserPromptSubmit`-Hook;
- `autoMemoryEnabled: false`;
- breite allow-Regeln wie `Read(//**)`, `WebFetch(domain:*)` und `Bash(git *)`, die erst nach dem Workspace-Trust-Dialog greifen.

`scripts/smoke.sh` startet echte Modell-Läufe und kostet Tokens. Die Eval-Suite und ihre Grenzen beschreibt [`cmd/evals/README.md`](cmd/evals/README.md); die Arbeitsregeln für dieses Repo stehen in [`CLAUDE.md`](CLAUDE.md).

## Weiterlesen

| Datei | Inhalt |
|---|---|
| [`cmd/README.md`](cmd/README.md) | Referenz je Skill, Pipeline, Voraussetzungen |
| [`DESIGN.md`](DESIGN.md) | Entwurfsnotizen, Messungen, verworfene Ansätze |
| [`CHANGELOG.md`](CHANGELOG.md) | Versionshistorie |
| [`examples/transcripts.md`](examples/transcripts.md) | Erwartete Ausgabeform der Skills |
| [`cmd/evals/README.md`](cmd/evals/README.md) | Eval-Suite für die Weiterentwicklung |
| [`CLAUDE.md`](CLAUDE.md) | Arbeitsregeln für dieses Repo |

## Lizenz

[MIT](LICENSE), © 2026 Marco Markl
