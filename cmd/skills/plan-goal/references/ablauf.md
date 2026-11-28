# Ablauf — Goal-Werkzeuge, Fortschrittsdatei, Endprüfer, Abschlussbericht

Diese Datei ist Arbeitsanweisung für `plan-goal`. Sie ergänzt den Body; wo beide etwas regeln, gilt der Body. Lies den Abschnitt, den du gerade brauchst, und nach einer Verdichtung erneut.

## Goal-Werkzeuge

SetGoal, GetGoal und PauseGoal sind nachladbare Werkzeuge. Sie stehen nur in interaktiven lokalen Sitzungen zur Verfügung und auch dort nicht überall; fehlen sie nach einer Suche per ToolSearch, gilt der `/goal`-Weg. Auf dem `/goal`-Weg nutzt du PauseGoal nicht, auch wenn es da ist, weil die Blockadeklausel eine Pause als erfüllt gelten ließe.

- **SetGoal** schlägt die Bedingung vor. Setz `ask_user` auf true: Der Nutzer sieht die Bedingung im Freigabedialog, und sie stammt aus deinem Zuschnitt, nicht aus seinen eigenen Worten. Der Vorschlag blockiert nicht; laut Werkzeugtext arbeitest du weiter, während er offen ist. Lehnt der Nutzer ab, erfährst du das nicht. Frag nicht nach der Entscheidung und schlag dieselbe oder eine umformulierte Bedingung nicht erneut vor. Im Plan-Modus lehnt SetGoal den Vorschlag ab, deshalb erst nach `ExitPlanMode`.
- **Fehlermeldungen von SetGoal**, etwa zum Plan-Modus, zu abgeschalteten Vorschlägen, zu einer offenen früheren Frage, zur Länge oder zu einer fehlenden interaktiven Sitzung: kein zweiter Versuch. Wechsle auf den `/goal`-Weg und zeig die Bedingung mit Blockadeklausel neu.
- **GetGoal** liest das aktive Goal und die letzte Begründung des Evaluators und sagt, wenn keines aktiv ist. Ruf es vor dem Vorschlag auf, um ein aktives Goal zu nennen, und wenn du nach einer Verdichtung den Faden verloren hast.
- **PauseGoal** nur, wenn allein der Nutzer den Blocker lösen kann: eine Entscheidung, ein Zugang, ein Fakt, ein Goal, das nicht mehr passt. Nie für Arbeit, die schwer oder langsam ist. Der Grund hat höchstens 500 Zeichen. Im Zug, in dem das Goal gesetzt wurde, wirkt PauseGoal nicht; dort schreibst du die Blocker-Meldung als normale Antwort. Die Prüfung läuft auch während der Pause weiter und beendet ein Goal, das sie für erfüllt oder unmöglich hält.
- Eine Antwort, die der Nutzer über ein Frage-Werkzeug gibt, setzt ein pausiertes Goal laut Werkzeugtext nicht fort. Fragen unter einem Goal stellst du deshalb immer als normale Antwort; für ein nicht pausiertes Goal ist das Verhalten nicht dokumentiert.
- **Goal-Status im Bericht:** Ein Goal gilt als gesetzt, wenn eine Nachricht „Goal set“ kam oder GetGoal es zeigt. Fehlt beides, schreibst du „Goal-Status unbekannt“, nie „ausstehend“. Nach einem Erfolg empfiehlst du kein `/goal clear`; ein erfülltes Goal endet von selbst.

## Fortschrittsdatei

Format und Ort wie bei `plan-execute`, damit `/cmd:plan-execute gross` und `/cmd:plan-goal` gegenseitig fortsetzen können:
- Ort: am Ort, auf den der `## Ablage`-Wegweiser der maßgeblichen Regeldatei für Wissen zeigt, sonst `PLAN-FORTSCHRITT.md` im Projektroot, nie unter `.claude/`.
- Kopf: Planpfad, Startzeit, Start-Commit (oder „kein Versionsstand“), dazu die Zeile `Goal-Bedingung: <Bedingung>` und der Weg (SetGoal oder `/goal`).
- Je Schritt eine Zeile `- [ ] <Nr> <Titel> · Kriterium: … · Ergebnis: …`; Goal-Schritte tragen am Ende `· Goal`.
- Darunter die Abschnitte „Abweichungen“ und „Blocker“.

N bemisst sich an den offenen Goal-Schritten. Prüft ein Kriterium „Arbeitsbaum sauber“ oder Ähnliches, ist die Fortschrittsdatei davon ausgenommen, und der Beleg sagt es. Die Datei gehört nicht in den Commit; der Bericht bietet an, sie zu löschen.

## Endprüfer

Nach dem letzten Goal-Schritt gibst du die Prüfung einem Prüfer mit frischem Kontext, im Vordergrund, damit sein Bericht im laufenden Zug steht; Hintergrundarbeit verschiebt die Bewertung. Sein Auftrag nennt Planpfad, Fortschrittsdatei und Start-Commit. Er prüft jeden Goal-Schritt mit `automatisch`-Kriterium selbst am Projektzustand, behandelt die Häkchen als Behauptungen, ändert nichts und meldet je Schritt bestanden, nicht bestanden oder nicht prüfbar, mit Beleg. Ein „nicht bestanden“ behandelst du wie eine Abweichung und prüfst danach erneut; besteht es nach der zweiten Runde, ist es ein Blocker. Zitier seinen Bericht in deiner Antwort, denn ob der Evaluator die Ausgabe eines Subagenten sieht, ist nicht belegt.

## Abschlussbericht

Als Chat-Notiz, das Ergebnis im ersten Satz:
- je Schritt, was umgesetzt wurde und womit er belegt ist;
- Abweichungen mit Ursache und Korrektur;
- Blocker und wo du angehalten hast;
- substanzielle Funde außerhalb des Plans;
- das Ergebnis der Endprüfung;
- das Glied, über das die Bedingung erfüllt ist, ausdrücklich als erfüllt benannt, und getrennt davon, ob der Plan fertig ist (nur über das Kriterium);
- den Goal-Status nach dem Abschnitt oben;
- die offenen Handgriffe des Nutzers und die `manuell`-Kriterien zur Abnahme;
- den Pfad der Fortschrittsdatei mit dem Angebot, sie zu löschen;
- den Commit-Status: committet wird nicht ungefragt; biete den Commit an und nenne den nächsten Schritt.
