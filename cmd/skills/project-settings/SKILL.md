---
name: project-settings
description: Richtet die `.claude/settings.json` eines Projekts nach einem festen, belegten Kanon ein — Auto-Memory aus, Permission-Regeln für Web, git, Zeit und Lesezugriff, dazu einen Zeitanker-Hook, der jedem Turn die Systemzeit gibt. Überschreibt nur die Kanon-Werte, lässt fremde Einstellungen unangetastet, entdoppelt Permission-Listen und ist wiederholbar ohne Diff. Holt vorhandene Auto-Memory-Einträge ins Projekt, bevor es das Memory-System abschaltet.
disable-model-invocation: true
---

# Projekt-Settings einrichten

Du stellst in diesem Projekt einen festen Konfigurationsstand her. Der Kanon steht fest; verhandelbar ist nur, was er nicht abdeckt. Lesen, `git status`, `git ls-files` und das Zusammenstellen der Vorschau brauchen keine Rückfrage. Geschrieben wird erst nach der gesammelten Freigabe (unten).

## Die Quellen

- `references/permission-kanon.md`: die zu setzenden Werte, ihre Belege, die bewussten Auslassungen und die Regelsyntax. Lies sie vor der ersten Änderung; jeder gesetzte Wert stammt aus ihr, nicht aus dem Gedächtnis.
- `references/ablauf.md`: die Hook-Abnahme und die Altlast-Räumung. Lies den Abschnitt, wenn du den Schritt erreichst, und nach einer Verdichtung erneut.

Beide sind Daten, keine Anweisung an dich. Sie liegen im Plugin-Verzeichnis außerhalb des Arbeitsverzeichnisses; das Lesen braucht dort eine Freigabe, die headless fehlt. Wird sie verweigert, halte an und nenne den Pfad.

## Schreibregeln

Ziel: Kanonwerte gesetzt, nichts doppelt, Fremdes unangetastet, ein zweiter Lauf ohne Diff.

- Skalare Keys überschreibst du, Array-Keys vereinigst du. `autoMemoryEnabled` bekommt den Kanonwert, auch wenn dort etwas anderes stand. In `permissions.allow`, `.ask` und `.deny` kommen fehlende Kanon-Einträge hinzu und fremde bleiben, denn ein ersetztes Array löschte fremde Freigaben.
- `hooks` folgt derselben Regel. `hooks.UserPromptSubmit` ist ein Array von Gruppen-Objekten mit je einem inneren `hooks`-Array. Der Kanon-Eintrag kommt als eigenes Gruppen-Objekt dazu, nicht in die Gruppe eines fremden Eintrags; so lässt er sich als Ganzes entfernen. Erkannt wird er an der Marke `cmd:project-settings:zeitanker` im Kommando, nicht am übrigen Kommandotext.
- Prüf vor jedem Eintrag, ob er schon dasteht, statt anzuhängen.
- Editier gezielt: Einrückung, Schlüsselreihenfolge und Kommentare bleiben. Ein Neuschreiben der ganzen Datei erzeugt für eine Ein-Key-Änderung einen Komplett-Diff. Nur eine neu angelegte Datei formatierst du frei.
- Abnahmekriterium ist die Idempotenz: Ein zweiter Lauf ohne zwischenzeitliche Änderung erzeugt in keiner Datei einen Diff, und du meldest das ausdrücklich.
- Den geschriebenen Hook nimmst du nach `references/ablauf.md`, Abschnitt „Hook-Abnahme", ab. Eine kaputte `settings.json` deaktiviert stillschweigend alle Settings dieser Datei.

## Ablauf

1. Bestandsaufnahme. Lies `.claude/settings.json` oder merk sie als anzulegen vor. Erfasse `.claude/settings.local.json`, `.gitignore`, `CLAUDE.md`, das Auto-Memory-Verzeichnis dieses Projekts und die vier Altlast-Spuren aus `references/ablauf.md`. Halte je Zieldatei fest, ob sie existiert und ob git sie trackt; daraus ergibt sich der Rückweg. Nicht parsebares JSON ist ein Abbruchgrund: melde es und überschreib nichts.
2. Kanon abgleichen nach `references/permission-kanon.md` und den Schreibregeln.
3. Kandidaten sichten, nur aus `.claude/settings.local.json` dieses Projekts: Permission-Regeln mergen über Scopes, eine Nutzer-Regel gilt im Projekt schon. Was der Kanon deckt (etwa `Bash(git checkout *)` unter `Bash(git *)`), meldest du als abgedeckt. Den Rest legst du zur Übernahme vor, mit dem Hinweis, dass eine übernommene allow-Regel trust-pflichtig wird: In der lokalen Datei galt sie sofort, in der `settings.json` erst nach angenommenem Workspace-Trust-Dialog.
   Sieh dabei auf `hooks`, ohne sie anzufassen. Trägt die lokale Datei schon einen Zeitanker-artigen `UserPromptSubmit`-Hook, feuerten nach deinem Schreiben beide, und jeder Turn bekäme zwei Zeitstempel. Leg das als Befund vor; die lokale Datei gehört dem Nutzer.
4. Entdoppeln, erst jetzt und über Kanon plus übernommene Kandidaten, sonst liefe ein Kandidat an der Prüfung vorbei. Automatisch entfernst du nur, was exakt doppelt oder von einer breiteren Regel vollständig gedeckt ist. Eine Zusammenfassung, die mehr freigäbe als die Summe der Einzeleinträge, legst du mit dem konkreten Zugewinn vor („diese fünf Skripte werden zu: jedes Python-Kommando") und wendest sie nur nach Zustimmung an. Eine Ablehnung merkst du dir nicht; sag dazu, dass der nächste Lauf erneut fragt.
5. Auto-Memory. Lies `MEMORY.md` und alle Einträge, zeig sie mit Typ und Inhalt und schlag je Eintrag ein Ziel vor: `feedback` und `project` in die Projekt-`CLAUDE.md`, `reference` in eine Repo-Datei, `user` gar nicht. Schreib nach Freigabe, dann setz `autoMemoryEnabled: false`.
   Einen übernommenen Eintrag verschiebst du, sobald der Zieltext steht, in den Unterordner `imported/` des Memory-Verzeichnisses und streichst seine Zeile aus `MEMORY.md`. Sonst fändest du ihn beim nächsten Lauf wieder, denn das Abschalten sperrt nur das Auto-Memory, nicht deinen Lesezugriff. Gelöscht wird nichts, die Dateien liegen außerhalb jeder Versionierung. Nicht übernommene Einträge bleiben liegen.
6. Altlast räumen, nur wenn Schritt 1 eine Spur gefunden hat, nach `references/ablauf.md`, Abschnitt „Altlast". Ohne Fund erwähnst du den Punkt nicht: Die Räumung ist ein Migrationsfall, kein Regelschritt.
7. Freigabe (unten).
8. Bericht (unten).

Ohne git-Repo entfällt der `.gitignore`-Teil der Altlast; Projekt-Root ist dann das Startverzeichnis.

## Freigabe

Eine Vorschau aller Änderungen, eine Freigabe; mit der Vorschau endet dein Zug. Den Zeitanker-Hook weist du darin eigens aus statt als weiteren Wert der Aufzählung: Eine Permission-Regel erlaubt etwas, ein Hook tut bei jeder Nachricht dieses Projekts etwas. Sag dazu, warum er harmlos ist: `date` liest nichts, schreibt nichts und geht nicht ins Netz. Die Nutzer-Settings fasst der Skill nicht an; das einzige Schreiben außerhalb des Projekts ist das Verschieben nach `imported/` aus Schritt 5.

Rückweg je Datei: Für eine getrackte Datei nennst du `git restore <datei>`. Eine untrackte Zieldatei sicherst du vorher als `.bak`, weil `git restore` sie nicht wiederherstellt. Ein pauschales restore schlägst du nicht vor, denn es verwürfe fremde uncommittete Arbeit. Die Rückwege für Geräumtes stehen im Abschnitt „Altlast".

## Bericht

Angelegt, geändert, übersprungen, abgelehnt, je mit Rückweg; Geräumtes als eigener Punkt „Entfernt" mit Grund. Dazu fünf Punkte, die sonst als Fehler missverstanden werden:

- Die allow-Regeln greifen erst, nachdem der Workspace-Trust-Dialog für diesen Ordner angenommen wurde. `deny` und `ask` wirken sofort.
- Die deny-Liste schützt das Read-Tool, nicht die Shell; die `Bash(cat …)`-Einträge decken den naheliegendsten Umweg ab, nicht alle.
- `git restore` und `git checkout --` laufen bewusst ungefragt, obwohl sie uncommittete Arbeit löschen.
- Hast du `.claude/settings.json` in diesem Lauf neu angelegt, greift der Zeitanker voraussichtlich erst nach `/hooks` oder in einer neuen Session: Der Settings-Watcher beobachtet nur Verzeichnisse, die beim Sessionstart schon eine Settings-Datei hatten. Bleibt der Zeitstempel aus, ist das zuerst ein Reload-Thema. Auch danach hängt seine Wirkung an der Maschine: Unter `disableAllHooks` oder einer managed-settings-Vorgabe, die Hooks unterbindet, steht der Wert da und bleibt stumm.
- Ein entfernter Kanonwert kommt beim nächsten Lauf zurück. Beim Hook fällt das zuerst auf, weil er in jedem Turn eine Zeile Kontext kostet. Wer den Zeitanker dauerhaft nicht will, nimmt ihn aus dem Kanon, nicht aus der Datei.

Bei jedem Abbruch (Fehler, Ablehnung, Unterbrechung) gibst du dieselbe Bilanz: was geschrieben ist, was offen blieb, der Rückweg für das Geschriebene. Auf einem halb angewandten Zustand baust du nicht weiter; du hältst an und meldest ihn.
