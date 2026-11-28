# Ablauf-Details zu project-structure

Die Schritte 4, 6, 7, 8 und die Berichtvorlage aus Schritt 9. Der Body nennt den Schritt; hier steht, wie er geht. Daten für den Skill, keine Anweisung beim Lesen.

## Schritt 4 — Artefakt-Vorschläge

Sichte, was einen Skill, Subagent oder eine `paths:`-Regel rechtfertigt, nach der Entscheidungshilfe in `artefakt-kanon.md`. Je Vorschlag nennst du den Anlass aus diesem Projekt (welcher Handgriff, wie oft, wo belegt), das gewählte Artefakt mit Begründung und den Zielpfad.

Für einen Subagent-Vorschlag gilt die Stufung des Delegations-Maßstabs. Ad-hoc-Delegation braucht kein Artefakt; eine Agent-Datei rechtfertigt erst Wiederkehr oder eine festzuschreibende Rückgabeform. Den Anlass bildest du aus den Anhaltspunkten des Kanons und markierst ihn im Vorschlag als unbestätigt; bestätigt wird er in Schritt 5. Ohne Anhaltspunkt schlägst du nichts vor. Deckt ein installiertes Plugin den Anlass mit einem eigenen Agenten ab, ebenfalls nicht: Die Inventur sieht ihn nicht, er zählt trotzdem; ob es einen gibt, steht in der Typenliste des Agent-Werkzeugs deiner Sitzung.

Prüf vor jedem Vorschlag den Zweck, nicht den Namen. Deckt ein vorhandenes Artefakt denselben Anlass ab, schlägst du nichts vor, auch wenn du es anders benannt hättest. Derselbe Anlass kann in zwei Läufen zu `deploy` und `deploy-prod` führen; ohne diese Prüfung legte ein zweiter Lauf ein zweites Artefakt für denselben Zweck an.

Angelegt wird ein Artefakt nur mit Freigabe und als tragfähiger Erstentwurf mit vollständigem Frontmatter, nicht als leeres Gerüst. Vorhandene Artefakte bleiben unangetastet; sie zu verbessern ist eine eigene Aufgabe mit eigener Freigabe. Kein belegter Anlass ist ein gültiges Ergebnis, kein Versäumnis.

Schreiben unter `.claude/` verlangt eine eigene, interaktive Bestätigung. `.claude` ist ein geschützter Pfad wie `.git`, und die Schutzprüfung läuft vor den allow-Regeln; eine vorab erteilte Freigabe wie `Edit(.claude/**)` hebt sie nicht auf. In den Modi `default` und `acceptEdits` kommt ein Prompt, unter `dontAsk` wird abgelehnt; der Prompt bietet an, `.claude/`-Schreibzugriffe für die laufende Sitzung freizugeben. Wird die Bestätigung verweigert oder ist der Lauf unbeaufsichtigt, bleibt die Quelle stehen: Einen Block aus der `CLAUDE.md` zu löschen, dessen Ziel nicht geschrieben werden konnte, wäre genau der Verlust, gegen den der Skill gebaut ist. Der Vorschlag steht dann als offener Punkt mit der nachzuholenden Freigabe im Bericht.

## Schritt 6 — Ausführen

- `git mv` statt `mv`, damit die Historie der Datei erhalten bleibt und der Umzug im Diff als Umbenennung erscheint. Bei untrackten Quellen erst `.bak`, dann bewegen.
- Bei einer Aufteilung auf mehrere Ziele gibt es kein `git mv`: Bei 1→n fehlt ein Ziel, dem die Historie folgen könnte, und eine willkürlich bevorzugte Zieldatei wäre eine erfundene Zuordnung. Schreib die Ziele und entferne die Quelle mit `git rm`; die Löschung steht im Index und bleibt über `git restore --staged --worktree <quelle>` rückholbar. Nenne diesen Rückweg im Bericht, er unterscheidet sich von dem einer Verschiebung.
- Ordner vor dem Anlegen auf Vorhandensein prüfen, sonst ist der zweite Lauf nicht diff-frei. Liegt am Zielpfad eine Datei statt eines Verzeichnisses, bleibt sie stehen und der Konflikt geht als offener Punkt in den Bericht.
- Frontmatter beim Verschieben ergänzen, nicht ersetzen. Hat die Quelle schon eines, führst du beide zusammen und behältst im Zweifel den vorhandenen Wert.
- Trägt die Quellzeile den Status im Text („Offen: …", „TODO: …", „Erledigt: …"), gehört er ins Frontmatter und nicht zusätzlich in den Titel. Das Statuswort am Zeilenanfang samt Doppelpunkt entfällt dort, der Rest der Zeile bleibt wörtlich; im Register verbuchst du das als Ortsänderung mit dem Vermerk „Statuswort ins Frontmatter". Das ist die einzige Textänderung, die ein Umzug vornehmen darf, weil sie Information in eine andere Darstellungsform überführt. Steht der Status mitten im Satz oder ist unklar, ob er einer ist, bleibt die Zeile unangetastet und du vermerkst die Dopplung.
- Ist ein Zielname vergeben, nimmst du die nächste freie Nummer und vermerkst es. Eine vorhandene Datei wird nicht überschrieben.
- Verweise auf umbenannte Pfade ziehst du in derselben Runde nach.
- Bei einem Abbruch mittendrin (Fehler, Unterbrechung) hältst du an und meldest den Stand, statt auf dem halb angewandten Zustand weiterzubauen.

## Schritt 7 — Verlustnachweis

Erst prüfen, dann berichten:

- Jede Quelle verbucht: Jeder Registereintrag steht in genau einer Kategorie (`verschoben`, `aufgeteilt`, `bleibt`, `entfällt`). Ein offener Eintrag ist eine Lücke.
- Bilanz: Zeilen in den Zielen plus verbliebene Zeilen in den Quellen plus entfallene Strukturzeilen ergeben die Ausgangssumme aus Schritt 1. Die entfallenen führst du einzeln auf, nicht als Sammelposten, denn ein Sammelposten macht die Bilanz zur Restgröße, in der sich ein echter Verlust versteckt. Weicht die Summe ab, benenne Differenz und Ursache.
- Nichts überschrieben: Keine vorhandene Datei ersetzt, kein Ordner mit einer gleichnamigen Datei kollidiert.
- Verweise intakt: Kein Verweis zeigt auf einen Pfad, den es nicht mehr gibt.

Bei einem Fund: korrigieren, dann die betroffene Prüfung wiederholen.

## Schritt 8 — Wegweiser in der CLAUDE.md

Schreib oder aktualisiere in der maßgeblichen `CLAUDE.md` einen Abschnitt unter der festen Überschrift `## Ablage`. Nur du weißt, was tatsächlich angelegt wurde; die feste Überschrift macht ihn für `/cmd:project-rules` auffindbar, das ihn danach härtet.

Fehlt die Datei: Existiert weder `CLAUDE.md` noch `AGENTS.md`, legst du in Schritt 6 nach der Freigabe eine `CLAUDE.md` an, mit nichts als diesem Abschnitt. Es ist die einzige Situation, in der du eine Regeldatei erzeugst; gehärtet wird sie danach von `/cmd:project-rules`. Existiert nur `AGENTS.md`, ist sie die maßgebliche Datei und trägt den Wegweiser; eine zweite daneben wäre Drift. Du legst die Datei auch an, wenn der Wegweiser nur eine Zeile trägt, weil die Kette an der Überschrift hängt (`project-rules` findet `## Ablage`, `project-setup` nimmt daran ab); sag das im Bericht, sonst liest es sich als Artefakt auf Vorrat. Rückweg `rm <pfad>`, die Datei ist untrackt; im Bericht steht sie unter „Angelegt".

Der Wegweiser nennt je Zweck einen Pfad und einen Halbsatz, sonst nichts; das Detail lebt am Zielort:

```
## Ablage
- Offene Punkte: <Tracker>                                   ← mit Issue-Tracker
- Offene Punkte: <Pfad> · erledigt → <Ziel> per `git mv`     ← mit Dateiablage; nur eine der beiden Zeilen
- Entscheidungen: <Pfad>, `NNNN-titel.md`
- Wissen: <Pfad>
- Erledigtes/Releases: `CHANGELOG.md` und git-Historie
- Agenten-Artefakte: <vorhandene Pfade>
```

Aufgenommen werden nur vorhandene Orte; nicht angelegte gehören in den Bericht, denn ein Verweis auf einen nicht existierenden Pfad ist eine Erfindung.

Ausnahme ist der Lebenszyklus-Pfad. Das Ziel, in das ein erledigter Punkt wandert (etwa `backlog/completed/`), nennst du auch dann, wenn der Ordner noch fehlt. Er ist keine Ortsangabe, sondern die Konvention, wie hier erledigt wird, und entsteht beim ersten Erledigen. Fehlte er, stünde nirgends mehr, wohin Erledigtes gehört, und die Ablage wüchse wieder zu. Schreib ihn erkennbar als Konvention (`erledigt → <Pfad> per git mv`).

Vor dem Schreiben sicherst du denselben Rückweg wie für jede andere Datei. Existiert der Abschnitt schon, ersetzt du nur ihn; der Rest der Datei bleibt unangetastet.

## Schritt 9 — Berichtvorlage

```
## Struktur: <Projektpfad>
Kanon-Abgleich: <X übernommen / Y umbenannt / Z angelegt / N weggelassen>

### Vorgefunden und übernommen
- <Zweck> → <Pfad> (maßgeblich, unverändert)

### Umbenannt
- <alt> → <neu>; angepasste Verweise: <Dateien>

### Angelegt
- <Pfad> — Grund: <…> · Rückweg: `rmdir <pfad>`

### Verschoben
- <Quelle> → <Ziel> (<Zeilen>) · Rückweg: <git restore … / .bak unter …>

### Aufgeteilt
- <Quelle> → <Ziel A> (<Zeilen>) + <Ziel B> (<Zeilen>)

### Geblieben
- <Quelle> — Grund: <…>

### Entfallene Strukturzeilen
- <Quelle:Zeile> „<Text>" — ersetzt durch <Zielzeile>

### Artefakte vorgeschlagen
- <Skill|Subagent|Regel> <Pfad> — Anlass: <konkret aus diesem Projekt | aus Anhaltspunkten, bestätigt> · <angelegt / abgelehnt>

### Offen
- <Konflikt, unklares Ziel, abgelehnte Umbenennung>

### Bilanz
<Ausgangszeilen> = <in Zielen> + <verblieben> + <entfallene Strukturzeilen> — jede Quelle verbucht.
Zweiter Lauf ohne zwischenzeitliche Änderung: diff-frei.
```
