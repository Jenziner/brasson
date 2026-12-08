# 3b. Einrichtung in ChatGPT

In ChatGPT heisst die Projektumgebung **Projekt** (Projects). Du richtest drei Projekte ein, eines je Agent.

Hinweis: Menuenamen aendern sich. Wo ein Pfad nicht sicher belegt ist, steht **PRUEFEN**.

## Einmalig: GitHub verbinden

1. In den Einstellungen den Bereich fuer **Apps** bzw. **Connectors** oeffnen und GitHub verbinden (PRUEFEN: Bezeichnung und Verfuegbarkeit haengen von Tarif und Workspace ab).
2. Bei der Autorisierung nur die benoetigten Repos freigeben.
3. Bei Business-Workspaces muessen Verbindungen teils von einem Admin freigeschaltet werden.

**Schreibzugriff (Annahme, nicht bestaetigt):** Die offizielle GitHub-Anbindung von ChatGPT ist nach der Dokumentation von OpenAI vor allem zum Lesen und Suchen gedacht. Ob ein Agent damit Branches und Pull Requests schreiben kann, ist **offen** und muss in deiner Umgebung getestet werden. Vorerst gilt: Lesen der Agenten-Repos wird vermutlich gehen, Schreiben ins Projekt-Repo nicht sicher. Plane den Ausweichweg aus [Kapitel 2](02-github-quickstart.md) ein.

## Pro Agent: Projekt anlegen

1. Neues Projekt anlegen, Name z. B. `BRASSON ucg`, `BRASSON ans`, `BRASSON and`.
2. In den Projekteinstellungen im Feld fuer die **Anweisungen** (Instructions) den Prompt eintragen: Im Agenten-Repo die Datei `system-prompt.md` oeffnen und den Text **ab dem Wort ROLLE** kopieren.
3. GitHub fuer das Projekt verfuegbar machen (PRUEFEN: in manchen Versionen waehlt man die Quelle im Chat ueber die Auswahl der Apps).

## Testen

Neuen Chat im Projekt starten und «Hallo» schreiben. Der Agent muss seine Regeln aus dem Agenten-Repo lesen koennen, die Version nennen (ucg v1.0.0, ans v2.5.0, and v2.5.0) und nach Profil, Projekt-Repo und Ziel-Branch fragen. Kann er das nicht, siehe Ausweichweg: `playbook.md` und `templates/` aus dem Agenten-Repo herunterladen und im Chat als Dateien hochladen.
