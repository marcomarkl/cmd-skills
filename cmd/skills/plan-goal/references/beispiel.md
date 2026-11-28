# Beispiel — Ausgabe vor ExitPlanMode, beide Wege, Abraten

Diese Datei zeigt die **Form** an einem erfundenen Plan. Sie ist Arbeitsanweisung an dich, kein Zieltext: Nichts hieraus gilt für den Plan, den du gerade umsetzt, und keine Bedingung wird von hier übernommen.

Der Plan stellt einen Datumsparser auf ein neues Format um, in fünf Schritten:

```
1. Parser auf ISO-Datum umstellen      · Kriterium: npm test besteht                        · automatisch
2. Alle Aufrufstellen migrieren        · Kriterium: grep -rn parseDateOld src | wc -l ist 0 · automatisch
3. Typen nachziehen                    · Kriterium: npx tsc --noEmit ohne Fehler            · automatisch
4. Lint                                · Kriterium: npm run lint ohne Fehler                · automatisch
5. Branch pushen und PR öffnen         · Kriterium: PR existiert                            · automatisch
```

## Ausgabe vor ExitPlanMode, Weg über die /goal-Zeile

```
Zuschnitt: Das Goal umfasst die Schritte 1 bis 4. Schritt 5 (Push und PR) wirkt nach außen
und bleibt dein Handgriff nach dem Goal.

Weg: /goal-Zeile (SetGoal ist in dieser Sitzung nicht verfügbar).

Bedingung (383 Zeichen):
Im Verlauf zeigt `npm test && npx tsc --noEmit && npm run lint; echo exit=$?` exit=0 und
`grep -rn parseDateOld src | wc -l` die Ausgabe 0, und der zuletzt zitierte Bericht des
Endprüfers meldet die Schritte 1 bis 4 als bestanden oder nicht prüfbar mit Grund, oder 12 Züge
sind erreicht, oder die letzte Antwort meldet einen Blocker, den nur der Nutzer lösen kann, mit
Art und Beleg.

Ein Goal ändert den Permission-Modus nicht; für einen unbeaufsichtigten Lauf wähl beim Verlassen
des Plan-Modus Auto mode.
```

Nach der Freigabe legst du die Fortschrittsdatei an und gibst die Zeile aus:

```
/goal Im Verlauf zeigt `npm test && npx tsc --noEmit && npm run lint; echo exit=$?` exit=0 und `grep -rn parseDateOld src | wc -l` die Ausgabe 0, und der zuletzt zitierte Bericht des Endprüfers meldet die Schritte 1 bis 4 als bestanden oder nicht prüfbar mit Grund, oder 12 Züge sind erreicht, oder die letzte Antwort meldet einen Blocker, den nur der Nutzer lösen kann, mit Art und Beleg.

Voraussetzungen: vertrauenswürdiger Workspace, Hooks nicht gesperrt. Danach: Schritt 5 ist dein Handgriff.
```

## Dieselbe Bedingung auf dem SetGoal-Weg

Ohne Blockadeklausel, weil PauseGoal anhält:

```
Im Verlauf zeigt `npm test && npx tsc --noEmit && npm run lint; echo exit=$?` exit=0 und `grep -rn parseDateOld src | wc -l` die Ausgabe 0, und der zuletzt zitierte Bericht des Endprüfers meldet die Schritte 1 bis 4 als bestanden oder nicht prüfbar mit Grund, oder 12 Züge sind erreicht.
```

## Abraten

Ein anderer Plan gestaltet die Startseite neu; seine Kriterien lauten „wirkt aufgeräumter“, „Farben stimmig“ und „Anmeldung schneller gefunden (manuell)“.

```
Kein Goal. Die Kriterien der drei Schritte sind subjektiv; kein Befehl kann sie im Verlauf
belegen, und der Evaluator urteilt nur über den Verlauf. Ein Goal würde so lange weiterlaufen,
bis die Turn-Grenze greift, ohne dass „fertig“ prüfbar wäre.

Setz den Plan mit /cmd:plan-execute um; dort fragt der Lauf bei offenen Punkten nach.
```
