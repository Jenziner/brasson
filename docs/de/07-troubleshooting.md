# 7. Fehlersuche

Die Agenten sagen es sofort, wenn sie etwas nicht lesen oder schreiben können. Nutze die Tabelle, wenn du nicht weiterkommst.

| Symptom | Mögliche Ursache | Was tun |
|---|---|---|
| Agent kann sein Regel-Repo nicht lesen | GitHub-Anbindung fehlt oder ist im Space bzw. Projekt nicht aktiviert | Anbindung prüfen (Kapitel 3). Ausweichweg: `playbook.md` und `templates/` (bei and: `tools/`) herunterladen und im Chat als Dateien anhängen |
| Agent nennt eine andere Version als erwartet | Prompt veraltet kopiert | Prompt aus dem Agenten-Repo neu ab «ROLLE» kopieren, Tag mit dem README des Agenten vergleichen |
| Agent kann nicht ins Projekt-Repo schreiben | Anbindung ohne Schreibzugriff | Ausweichweg in Kapitel 2: Dateien aus dem Chat in einen Branch hochladen, PR selbst eröffnen |
| Kein Branch auffindbar, Repo wirkt leer | Repo ohne Startdatei angelegt | Im Repo eine README-Datei anlegen |
| Agent gibt Antworten «aus dem Gedächtnis» | Regeln wurden nicht gelesen | Neu starten oder auffordern, die Regeln aus dem Repo zu lesen. Die Agenten arbeiten nie aus dem Gedächtnis weiter |
| Agent erfindet Angaben | Lücke in den Eingaben | Auf «ASSUMPTION» bestehen und bestätigen oder verwerfen |
| Chat wird lang und unscharf | Ausschnitt zu gross | Teil-Chats mit dem Start-Prompt der Vorlage, Stand in der STATUS-Datei festhalten |
| Rote Prüfung (Action) am PR | Formale Lücke in Doku, Spezifikation oder Erzeugung | Meldung lesen, ursächlich beheben. Bewusst akzeptierte Meldungen gehören in die `…-check-ignore.txt`, die Prüfung nicht abschalten |
| Mensor meldet Widerspruch zur Use-Case-Doku | Denkmodell von ActaNova passt nicht zu den Use Cases | Rückfrage in `spec/rueckfragen.md` beantworten. Änderungen an den Use Cases in einem Scriba-Chat |
| Machinator meldet eine fehlende Typ-ID | Offener Punkt im Playbook von and | Nicht raten. Beim Autor melden oder einen Beispielexport aus ActaNova liefern |
| Importfehler in ActaNova | Fehlerklasse A, B oder C | Meldung im Machinator-Chat teilen (Kapitel 5). Excel nie von Hand ändern |
| Prozess verhält sich nach Änderung seltsam | Alte Vorlage im Testsystem noch vorhanden | Vorlage im Testsystem entfernen oder neue verwenden |
| Aktivierung lässt sich nicht importieren | Fehlende Berechtigung | Administrator einbeziehen (Kapitel 5) |
| Agent will ein Passwort oder einen Schlüssel eintragen | Konfiguration enthält ein Geheimnis | Stoppen. Geheimnisse gehören in den Vault, höchstens dessen Name in die Konfiguration |
| Erwartete Funktion fehlt | Grenze des Agenten | Kapitel 6 prüfen |

## Rückmeldung an den Autor

Erfahrungen aus Projekten sind der wichtigste Beitrag: Was hat der Chat falsch verstanden, welche Regel hat gefehlt? Die Agenten-Repos nehmen Issues und Pull Requests an.
