# Projektprofile — die fünf Denkhilfen

Diese Datei gehört zu Schritt 2 von `/cmd:project-rules`. Sie ist Arbeitsanweisung an dich, kein Zieltext: Nichts hieraus wird in die gehärtete Datei kopiert. Sie lädt selbst keine weitere Datei.

Die Profile sind Denkhilfen, keine starren Tabellen: Prüfe jede Zuordnung gegen das konkrete Projekt und weiche begründet ab, wenn es passt. Jede Zeile ordnet alle zehn Kataloge zu; ein Katalog, der in keiner Spalte steht, wäre ein Versehen.

| Projektart | Kern (gründlich übernehmen) | Situativ (nur bei Anlass) |
|---|---|---|
| **Software/Coding (Mensch im Loop)** | Aufgabenzerlegung, Ausführung (inkl. Build/Test/Lint), Fehler, Sprache, Umfang (Auftrag ist der Umfang, gezielt editieren) | Sicherheit: commit/push/Geheimnisse ja, MCP/Deploy nur bei Evidenz · Kontext bei großem Repo · Ausgabe bei langen Läufen und Berichten · Ablage ab mehreren Mitwirkenden oder langer Laufzeit; Artefakte *anlegen* dann, die Regel dafür schon ab langer Laufzeit |
| **Autonomer Agent / agentisches System** | Sicherheit, Fehler, Kontext, Ausführung, Ablage, Umfang (wann anhalten, Nebenbefunde melden), Ausgabe (Berichte werden ohne Kontext gelesen) | Aufgabenzerlegung je nach Aufgabenkomplexität · Artefakte, sobald Abläufe sich wiederholen · Sprache, sobald das System selbst Code schreibt |
| **Daten / Analyse / Research** | Ausführung (v. a. keine Erfindung), Kontext, Ablage (Befunde überleben die Session), Ausgabe (Ergebnis im ersten Satz, fremder Wortlaut) | Zerlegung · Sicherheit v. a. Datenabfluss/Geheimnisse · Fehler geringer · Umfang bei Skripten und Notebooks · Artefakte für wiederkehrende Auswertungen · Sprache bei Bezeichnern in Notebooks und Skripten |
| **Infrastruktur / DevOps** | Sicherheit (Deploy, CI, Secrets), Fehler (Rollback), Artefakte (Runbooks als Skill), Sprache (Branch-Namen, Konfig-Schlüssel, DB-Spalten), Umfang (nichts Unverlangtes an laufenden Systemen) | Zerlegung, Ausführung · Kontext bei großen Systemen · Ausgabe bei Betriebsberichten · Ablage v. a. für Entscheidungen |
| **Bibliothek / Framework** | Ausführung, Aufgabenzerlegung, Ablage (Entscheidungen und öffentliche Doku), Sprache (öffentliche API-Namen wiegen hier am schwersten), Umfang (keine Lösung nur für Testfälle) | Fehler/Kontext situativ · Sicherheit v. a. Secrets/geringste Rechte · Ausgabe bei öffentlicher Doku · Artefakte *anlegen* selten nötig, die Regel dafür trotzdem ab langer Laufzeit |

Passt keine Zeile, beschreibe das Profil in eigenen Worten anhand derselben Frage: *Handelt der Agent selbstständig nach außen? Läuft er lang? Berührt er Geheimnisse/Deploys? Wird gebaut und getestet? Liest jemand seine Berichte ohne den Verlauf?* Daraus folgt, welche Disziplinen tragen.
