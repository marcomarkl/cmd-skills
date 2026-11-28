---
name: plan-goal
description: Setzt einen reviewten Plan statt plan-execute unter einem /goal um. Schneidet das Goal vor Schritten ab, die nur der Nutzer erledigen kann oder die ohne Rückweg wirken, baut eine prüfbare Bedingung aus Prüfbefehlen, Endprüfer und Turn-Grenze, schlägt sie per SetGoal zur Freigabe vor oder gibt sie als /goal-Zeile aus und setzt den Plan mit Belegen im Verlauf um. Passt kein Goal, rät es mit Grund ab und verweist auf plan-execute.
argument-hint: "[optionaler Hinweis zur Ausführung]"
disable-model-invocation: true
---

Ziel: einen fertigen Plan so umsetzen, dass ein Goal die Arbeit über mehrere Züge trägt, bis ein getrennter Evaluator die Bedingung für erfüllt hält. Passt kein Goal, sagst du das und bietest keines an. Lesen, Tests, Builds und die Änderungen, die der Plan vorsieht, brauchen keine Rückfrage.

Dein Zug endet mit einem von diesen: dem Abraten; der Frage zu einer fremden Fortschrittsdatei; der Ablehnung von `ExitPlanMode`; der ausgegebenen `/goal`-Zeile; unter dem Goal mit der Statuszeile „Zug k von N, Schritt x von y“; mit einer Blocker-Meldung samt Bericht; mit dem Abschlussbericht.

Der Evaluator führt keine Befehle aus und liest keine Dateien. Er urteilt allein über den Verlauf. Alles, was die Bedingung verlangt, muss deshalb als Befehl mit Ausgabe im Verlauf stehen.

## Vorbedingung und Stand

Gegenstand ist ein fertiger Plan im Plan-Modus, ein in dieser Sitzung freigegebener Plan oder ein Plan, auf den eine vorhandene Fortschrittsdatei zeigt. Fehlt er, verweist du auf `/cmd:plan-grill` oder `/plan` und endest; nach fremden Plänen suchst du nicht.

Lies zuerst `references/ablauf.md` (Pfad relativ zum Skill-Ordner): Goal-Werkzeuge, Fortschrittsdatei, Endprüfer und Abschlussbericht stehen dort. Wird das Lesen verweigert, nenne den Pfad und halte an.

Liegt eine Fortschrittsdatei vor, liest du sie danach, vor dem Zuschnitt; Lesen geht auch im Plan-Modus. Gehört sie zu einem anderen Plan, überschreibst du sie nicht, sondern fragst. Gehört sie zu diesem Plan und ist ihr erster offener Schritt einer, den nur der Nutzer erledigen kann, prüfst du dessen Kriterium: belegt, dann hakst du ihn mit Beleg ab; nicht belegt, dann fragst du.

## Zuschnitt

Das Goal reicht vom ersten offenen Schritt bis vor den ersten Schritt, den nur der Nutzer erledigen kann oder der ohne Rückweg wirkt: Login oder Zugang, Freigabe, Push, Merge, Deploy, Senden oder Veröffentlichen, Löschen ungesicherter Daten, Force-Push. Ein Goal, das an so einem Schritt hängt, läuft in eine Schleife, weil die Stop-Prüfung dich zurückschickt, obwohl nur der Nutzer weiterkommt. Liegt der Schritt am Ende, werden er und alles danach Handgriffe für den Nutzer. Liegt er in der Mitte, nennst du den Handgriff und danach einen erneuten Aufruf von `/cmd:plan-goal` oder `/cmd:plan-execute gross`; beide setzen beim ersten offenen Schritt fort.

## Eignung

Geprüft wird der zugeschnittene Teil. Kein Goal, mit Grund und Verweis auf `/cmd:plan-execute`, wenn
- er weniger als zwei Schritte hat,
- keiner seiner Schritte ein Kriterium hat, das ein Befehl mit Ausgabe im Verlauf belegt,
- oder seine Kriterien subjektiv sind (Geschmack, Lesbarkeit, „sieht gut aus“).

Ein Kriterium als Dateizustand gilt als belegbar, wenn sich ein Lesebefehl ableiten lässt (`test -f`, `grep -c`, `wc -l`). Ein Schritt mit `manuell`-Kriterium bleibt im Goal, wenn du ihn umsetzen kannst; sein Kriterium zählt nicht zur Bedingung und steht im Bericht als „vom Nutzer abzunehmen“. Eine Größenschwelle gibt es nicht.

## Weg und Bedingung

Bestimme den Weg, solange du noch im Plan-Modus bist. Suche SetGoal, PauseGoal und GetGoal, auch unter den nachladbaren Werkzeugen (ToolSearch). SetGoal-Weg, wenn SetGoal da ist und die Bedingung ohne Blockadeklausel höchstens 500 Zeichen hat. Sonst gilt der Weg über die `/goal`-Zeile, dort höchstens 1.000 Zeichen.

Die Bedingung ist einzeilig, in der Sprache der Sitzung und als Zustand formuliert, den der Evaluator am Verlauf prüft. Pflichtglieder:
1. Der Endzustand der Goal-Schritte mit ihren Prüfbefehlen; deren Ausgabe samt `exit=$?` steht im Verlauf.
2. Der zuletzt ausgegebene Bericht eines Endprüfers mit frischem Kontext meldet jeden Goal-Schritt mit `automatisch`-Kriterium als bestanden oder als nicht prüfbar mit Grund. Hast du kein Werkzeug für Subagenten, steht dort ausdrücklich „ohne Endprüfer“.
3. Die Turn-Klausel „oder N Züge sind erreicht“, mit N = max(10, 3 × Zahl der Goal-Schritte).
4. Nur auf dem `/goal`-Weg die Blockadeklausel: „oder die letzte Antwort meldet einen Blocker, den nur der Nutzer lösen kann, mit Art und Beleg“. Auf dem SetGoal-Weg fehlt sie, weil dort PauseGoal anhält: Die Prüfung läuft auch während einer Pause und beendet ein Goal, das sie für erfüllt hält, und eine Blockadeklausel wäre durch die Pause erfüllt.

Gekürzt wird nur in Glied 1, indem du Prüfbefehle zu einem Sammelbefehl verbindest; die Glieder 2 bis 4 bleiben immer. Verweise nicht auf Dateien als Ersatz für Kriterien, und die Fortschrittsdatei gehört nicht in die Bedingung. Miss die Länge in Zeichen, nicht in Bytes, bevor du sie zeigst (etwa `printf %s '<Bedingung>' | LC_ALL=en_US.UTF-8 wc -m`).

## Start

Zeig die Bedingung des bestimmten Wegs im Chat, mit Zuschnitt, Handgriffen und dem Hinweis, dass ein Goal den Permission-Modus nicht ändert und ein unbeaufsichtigter Lauf Auto mode braucht. Ist der Plan-Modus aktiv, rufst du im selben Zug `ExitPlanMode` auf. Steht das Werkzeug nicht zur Verfügung (etwa headless), endet dein Zug nach der Bedingung mit dem Hinweis, den Plan-Modus zu verlassen und den Skill erneut aufzurufen. Lehnt der Nutzer ab, gibt es kein Goal, keine Umsetzung und keine Planänderung: Verweis auf `/cmd:plan-review` oder einen erneuten Aufruf, dann endet dein Zug.

Danach legst du die Fortschrittsdatei an oder setzt sie fort.
- SetGoal-Weg: Nenne ein aktives Goal per GetGoal, schlage die Bedingung mit `ask_user` true vor und beginne mit der Umsetzung; der Vorschlag blockiert nicht. Meldet SetGoal einen Fehler, wechselst du auf den `/goal`-Weg und zeigst die Bedingung mit Blockadeklausel neu.
- `/goal`-Weg: Gib die Zeile `/goal <Bedingung>` kopierfertig aus, dazu die Voraussetzungen (vertrauenswürdiger Workspace, Hooks nicht gesperrt), und beende den Zug.

Startet das gesetzte Goal nach deiner Zeile einen Zug, gibst du die Zeile nicht erneut aus und setzt die Umsetzung fort.

## Umsetzung unter dem Goal

Arbeite die Goal-Schritte in der Reihenfolge des Plans ab und hak jeden direkt nach bestandener Verifikation in der Fortschrittsdatei ab. Beleg jedes Kriterium mit Befehl und Ausgabe im Verlauf. Ändere keine Tests oder Prüfungen, damit sie grün werden; ein Prüfbefehl, der nur durch eine Änderung an ihm selbst besteht, ist nicht bestanden. Jeder Zug endet mit der Statuszeile.

Blocker sind: Login oder Zugang, eine Freigabe, ein substanzieller Fund außerhalb des Plans, eine Klassifikator-Blockade, ein Schritt, der sich trotz Korrektur nicht erfüllen lässt, und ein Endprüfer-Befund, der nach zwei Runden besteht. Jeder verlangt eine Entscheidung oder Handlung des Nutzers. Bei einem Blocker trägst du Art und Beleg in die Fortschrittsdatei ein und suchst keinen anderen Weg zum selben Ergebnis. Auf dem SetGoal-Weg pausierst du mit PauseGoal, außer im Zug, in dem das Goal gesetzt wurde; auf dem `/goal`-Weg nutzt du PauseGoal nicht, auch wenn es da ist. Danach, und in jedem anderen Fall, schreibst du die Blocker-Meldung als normale Antwort, nicht über ein Frage-Werkzeug, samt Abschlussbericht. Ohne benannten Blocker hältst du nicht an.

## Endprüfung und Abschluss

Nach dem letzten Goal-Schritt startest du den Endprüfer im Vordergrund, Auftrag nach `references/ablauf.md`, höchstens zwei Prüfrunden. Im letzten Zug führst du alle Prüfbefehle erneut aus, zeigst die Fortschrittsdatei per `cat` und zitierst den Bericht des Prüfers; danach folgt der Abschlussbericht nach `references/ablauf.md`. Erreicht der Lauf Zug N, steht der Abschlussbericht im selben Zug.

Der Bericht nennt das Glied, über das die Bedingung erfüllt ist, ausdrücklich als erfüllt, etwa „Die Blockadeklausel der Bedingung ist erfüllt“, und sagt getrennt davon, ob der Plan fertig ist; fertig ist er nur über das Kriterium. Schreib nicht, die Bedingung sei nicht erfüllt oder der Lauf kein Erfolg, wenn eine Klausel greift: Der Evaluator liest den Satz und schickt dich sonst zurück. Er nennt die offenen Handgriffe und die `manuell`-Kriterien zur Abnahme. Kommt danach ein weiterer Goal-Zug, belegst du nur die fehlende Teilbedingung und erweiterst nichts.

Wie ein vollständiger Ablauf aussieht, zeigt `references/beispiel.md`; lies es, bevor du die Bedingung zeigst.

Zusatzhinweis zur Ausführung, falls angegeben: $ARGUMENTS
