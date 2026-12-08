# 3b. Einrichtung in ChatGPT

In ChatGPT heisst die Projektumgebung **Projekt** (Projects). Du richtest drei Projekte ein, eines je Agent.

Hinweis: Menünamen ändern sich. Wo ein Pfad nicht sicher belegt ist, steht **PRÜFEN**.

## Einmalig: GitHub verbinden

1. In den Einstellungen den Bereich für **Apps** bzw. **Connectors** öffnen und GitHub verbinden (PRÜFEN: Bezeichnung und Verfügbarkeit hängen von Tarif und Workspace ab).
2. Bei der Autorisierung nur die benötigten Repos freigeben.
3. Bei Business-Workspaces müssen Verbindungen teils von einem Admin freigeschaltet werden.

**Schreibzugriff (Annahme, nicht bestätigt):** Die offizielle GitHub-Anbindung von ChatGPT ist nach der Dokumentation von OpenAI vor allem zum Lesen und Suchen gedacht. Ob ein Agent damit Branches und Pull Requests schreiben kann, ist **offen** und muss in deiner Umgebung getestet werden. Vorerst gilt: Lesen der Agenten-Repos wird vermutlich gehen, Schreiben ins Projekt-Repo nicht sicher. Plane den Ausweichweg aus [Kapitel 2](02-github-quickstart.md) ein.

## Pro Agent: Projekt anlegen

1. Neues Projekt anlegen, Name z. B. `BRASSON Scriba`, `BRASSON Mensor`, `BRASSON Machinator`.
2. In den Projekteinstellungen im Feld für die **Anweisungen** (Instructions) den Prompt eintragen: Im Agenten-Repo die Datei `system-prompt.md` öffnen und den Text **ab dem Wort ROLLE** kopieren.
3. GitHub für das Projekt verfügbar machen (PRÜFEN: in manchen Versionen wählt man die Quelle im Chat über die Auswahl der Apps).

## Testen

Neuen Chat im Projekt starten und «Hallo» schreiben. Der Agent muss seine Regeln aus dem Agenten-Repo lesen können, die Version nennen (scriba v1.1.0, an-mensor v2.6.0, an-machinator v2.6.0) und nach Profil, Projekt-Repo und Ziel-Branch fragen. Kann er das nicht, siehe Ausweichweg: `playbook.md` und `templates/` aus dem Agenten-Repo herunterladen und im Chat als Dateien hochladen.
