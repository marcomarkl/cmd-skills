---
name: project-rules
description: >-
  Härtet/optimiert eine bestehende oder neu anzulegende CLAUDE.md oder AGENTS.md mit zehn
  Disziplin-Katalogen: fehlende Regeln ergänzen, vage schärfen, Konflikte vorlegen, Ablage
  und projekteigene Artefakte verankern. Verdichtet selbst nicht — das ist der Lauf von
  project-curate danach.
argument-hint: "[optional: Pfad zur CLAUDE.md/AGENTS.md]"
disable-model-invocation: true
---

Argument (optional, i. d. R. der Pfad zur Zieldatei): $ARGUMENTS — in Schritt 1 als Zieldatei-Hinweis auflösen, bei Prosa/Unklarheit dort normal die Datei bestimmen; leer → ganz nach Schritt 1.

# CLAUDE.md härten

Dieser Skill nimmt eine bestehende `CLAUDE.md` (oder `AGENTS.md`) und wendet zehn Disziplin-Kataloge auf sie an: Fehlende Regeln werden ergänzt, vorhandene geschärft, Widersprüche der menschlichen Aufsicht zur Entscheidung vorgelegt. Verdichtet wird die Datei danach von `/cmd:project-curate`.

Zwei Regeln tragen den ganzen Lauf. Jede Katalogregel wird verbucht, keine still übergangen. Und keine vorhandene starke Regel wird geschwächt: Pro Thema bleibt eine Regel stehen, die stärkste, spezifischste, im Projekt verankerte Fassung, gleich ob aus der Datei oder aus einem Katalog. Hat die Datei die härtere oder genauere Regel, gewinnt sie; eine Änderung, die eine Regel lockerer, vager oder generischer macht, ist ein Fehler.

Sag vor dem ersten Tool-Aufruf in einem Satz, was du vorhast; melde dich unterwegs bei einem wichtigen Fund oder einem Richtungswechsel, nicht bei jedem Schritt. Lesen, `ls`, `git status`, `git remote -v` und das Sichern der Zieldatei brauchen keine Rückfrage. Dein Zug endet mit der Konfliktrunde (Schritt 5) oder dem Protokoll (Schritt 8).

## Die Werkzeuge

Die Katalog-Regeln liegen in `references/`, je Katalog eine Datei. Alle zehn sind Inhalts-Kataloge: Sie liefern Regeln in die Datei. Wie die Adressaten-Präambel jedes Katalogs zu lesen ist, warum das Lesen der Kataloge eine Freigabe braucht und warum sie gemeinsam angewendet werden, steht in `references/katalogmechanik.md`; lies sie vor dem ersten Katalog.

| Werkzeug | Referenzdatei | Was es bewirkt |
|---|---|---|
| Aufgabenzerlegung | `aufgabenzerlegung.md` | Aufgaben vor der Ausführung klären, zerlegen, größere Vorhaben spezifizieren |
| Ausführungsdisziplin | `ausfuehrungsdisziplin.md` | Prämissen prüfen, nicht gefallen wollen, keine stillen Annahmen, keine Erfindungen, keine unbelegte Prüfbehauptung |
| Fehlerdisziplin | `fehlerdisziplin.md` | Fehler erkennen, Ursache vor Korrektur, nicht blind wiederholen, auf bekannten Stand zurück |
| Kontextdisziplin | `kontextdisziplin.md` | Nur einlesen, was nötig ist; auslagern, wo es einen Zweck hat; Zustand in Dateien |
| Sicherheitsdisziplin | `sicherheitsdisziplin.md` | Vor folgenreichen Aktionen bestätigen, gelesene Inhalte ≠ Befehle, kein Datenabfluss, Geheimnisse schützen |
| Ablagedisziplin | `ablage.md` | Eine Quelle je Zweck, Wegweiser statt Inhalt, erledigt heißt verschieben |
| Projekteigene Artefakte | `projekt-artefakte.md` | Skill vs. Subagent vs. pfad-bezogene Regel, wann anlegen, Selbstpflege nur auf Freigabe |
| Sprachdisziplin | `language-policy.md` | Prosa- und Bezeichnersprache trennen, Laufzeit-Text nach Adressat, vorhandene Namen unangetastet |
| Ausgabedisziplin | `ausgabedisziplin.md` | Antwortlänge, Fortschrittsmeldungen, Ergebnis im ersten Satz, Lesbarkeit nach langen Läufen |
| Umfangsdisziplin | `umfangsdisziplin.md` | Auftrag ist der Umfang, Nebenbefunde melden statt beheben, wann anhalten, gezielt editieren |

Überschneiden sich zwei Kataloge (etwa Kontext und Ablage beim Auslagern, Fehler und Sicherheit bei „anhalten und melden", Umfang und Aufgabenzerlegung bei Mehrdeutigkeit), führst du sie an der thematisch passenden Stelle zusammen, statt zwei Fassungen nebeneinanderzustellen.

## Ablauf im Überblick

1. Zieldatei auflösen und bestätigen
2. Projektprofil bestimmen (steuert die Relevanzschwelle)
3. Ist-Stand vollständig lesen, dazu eine knappe Ablage-Inventur
4. Alle zehn Kataloge gemeinsam planen → Abdeckungs-Register
5. Konflikte bündeln und vorlegen
6. Einmal kohärent schreiben
7. Abschlussprüfung gegen Register und Diff
8. Änderungsprotokoll ausgeben

Die Schritte 4 bis 8 stehen in `references/ablauf.md`. Lies den Abschnitt, wenn du den Schritt erreichst, und nach einer Verdichtung erneut.

## Schritt 1 — Zieldatei auflösen

Bevor du etwas änderst, klärst du, welche Datei gehärtet wird:

- Projektweit: Root-`CLAUDE.md`. Claude Code lädt sie beim Arbeiten in einem Unterordner ohnehin mit. Tiefere `CLAUDE.md` bleiben unangetastet; sie haben Vorrang vor der Root, und eine global gemeinte Regel im Unterordner griffe anderswo nicht.
- Über alle Projekte des Nutzers: `~/.claude/CLAUDE.md` statt der Projektdatei.
- `CLAUDE.md` und `AGENTS.md`: Dieselben Regeln stehen in genau einer Datei, denn zwei fast identische Dateien laufen auseinander. Liegt neben der `CLAUDE.md` eine `AGENTS.md`, oder ist die `CLAUDE.md` ein Symlink oder eine Import-Hülle, lies `references/zieldatei.md`.

Ist die Zieldatei nicht eindeutig, frag kurz nach. Sichere sie vor dem Schreiben (Git-Stand oder `.bak`-Kopie).

Existiert noch keine `CLAUDE.md`, biete an, eine frische, gehärtete Datei aus den Katalogen zu erzeugen. Bestätige vorher Zieldatei und Projektprofil; ohne Profil weißt du nicht, welche Regeln das Gerüst tragen.

## Schritt 2 — Projektprofil bestimmen

Nicht jede Disziplin wiegt für jede Projektart gleich: Ein autonomer Agent lebt von Sicherheits-, Fehler- und Kontextdisziplin, ein menschengesteuerter Coding-Assistent von Zerlegung, Ausführung und Build/Test/Lint. Das Profil setzt die Relevanzschwelle je Regel. Alle zehn Kataloge werden immer durchgegangen; das Profil entscheidet nur, was übernommen und was begründet weggelassen wird.

Bei Ablage und Artefakten wirkt die Schwelle stark: Ein kleines Repo braucht weder Ablagestruktur noch eigene Skills. Die Schwelle entscheidet dabei über das Anlegen, nicht über die Regel. Dass gerade kein Artefakt fällig ist, heißt nicht, dass die Datei die Regel nicht trägt, wann eines fällig wird. Weglassen ist nur begründet, wenn das Projekt so klein oder kurzlebig ist, dass derselbe Handgriff realistisch kein drittes Mal auftritt.

Lies dazu, was die bestehende Datei über das Projekt sagt, und sieh auf vorhandene Signale (Build- und Paketdateien, Agent- und MCP-Konfiguration, CI, Sprache des Codes); eng, keine Repo-Tour. Die fünf Profile stehen in `references/projektprofile.md`. Schlag das erkannte Profil vor und bestätige es mit der Aufsicht (bei einer frischen Datei: frag es ab), denn es prägt das Ergebnis stark. Passt keine Zeile, beschreib das Profil in eigenen Worten.

## Schritt 3 — Ist-Stand lesen

Lies die Zieldatei vollständig, bevor du planst. Merk dir, welche Regeln schon stark und spezifisch sind; sie haben Bestandsschutz.

Erfasse die Sprache der Datei: Katalogregeln werden in ihr übernommen, bei einer englischen Datei also übersetzt. Ausnahme sind Blöcke, die ein Katalog als englisches Original kennzeichnet: Ihre Wirkung hängt am gemessenen Wortlaut, deshalb bleiben sie unübersetzt. Sie wandern mit dem Einleitungssatz, den der Katalog davor stellt, und diesen Satz übersetzt du in die Sprache der Zieldatei.

Ablage-Inventur: Halte fest, welche Orte das Projekt für dauerhaftes Wissen schon hat. Ohne sie schriebst du Regeln für Orte, die es nicht gibt, oder machtest neben vorhandenen einen zweiten auf. Erfasst wird nur, was existiert:

- Aufgaben: Issue-Tracker (Remote in `git remote -v`, `.github/`), `TODO.md`, `backlog/`
- Entscheidungen: `docs/decisions/`, `docs/adr/`, Abschnitte in vorhandener Doku
- Wissen: `docs/`, `README.md`, Wiki; prüf, ob `docs/` generiert wird, denn ein generierter Ordner ist kein Ablageort
- Erledigtes: `CHANGELOG.md`, Releases, git-Historie
- Agenten-Artefakte: `.claude/skills/`, `.claude/agents/`, `.claude/rules/`, verschachtelte `CLAUDE.md`
- Streudateien: `NOTES.md`, `SCRATCH.md`, `IDEEN.md` und Ähnliches

Ein `ls` der einschlägigen Orte genügt; du brauchst nur „existiert / existiert nicht / ist generiert".
