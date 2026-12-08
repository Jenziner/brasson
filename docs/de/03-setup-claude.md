# 3c. Einrichtung in Claude

In Claude heisst die Projektumgebung **Projekt** (Projects). Du richtest drei Projekte ein, eines je Agent.

Hinweis: Menuenamen aendern sich. Wo ein Pfad nicht sicher belegt ist, steht **PRUEFEN**.

## Zwei Arten von GitHub-Anbindung

In Claude gibt es zwei verschiedene Dinge. Verwechsle sie nicht:

- **GitHub-Integration im Projektwissen:** Repo-Dateien werden ins Projekt eingelesen. Das ist nur lesend.
- **GitHub-Connector (MCP):** Claude greift im Chat live auf GitHub zu und kann, je nach Berechtigung, Branches, Commits und Pull Requests schreiben. **Diesen** brauchen die Agenten. Ein Kollege hat bestaetigt, dass Pfad A (Lesen der Agenten-Repos und Schreiben per PR) mit Claude funktioniert.

## Einmalig: GitHub verbinden

1. In den Einstellungen den Bereich **Connectors** oeffnen, GitHub hinzufuegen und mit deinem GitHub-Konto autorisieren (PRUEFEN: Bezeichnung, bei Team-Plaenen muss ein Admin den Connector ggf. freigeben).
2. Bei der Autorisierung nur die benoetigten Repos freigeben.
3. Schreibrechte nur auf das Projekt-Repo.

## Pro Agent: Projekt anlegen

1. Neues Projekt anlegen, Name z. B. `BRASSON ucg`, `BRASSON ans`, `BRASSON and`.
2. Im Feld fuer die **Projektanweisungen** (Instructions) den Prompt eintragen: Im Agenten-Repo die Datei `system-prompt.md` oeffnen und den Text **ab dem Wort ROLLE** kopieren.
3. Im Chat des Projekts den GitHub-Connector einschalten (PRUEFEN: Schalter im Chat-Eingabefeld).

## Testen

Neuen Chat im Projekt starten und «Hallo» schreiben. Der Agent muss seine Regeln aus dem Agenten-Repo lesen, die Version nennen (ucg v1.0.0, ans v2.5.0, and v2.5.0) und nach Profil, Projekt-Repo und Ziel-Branch fragen.

## Wenn etwas nicht klappt

- **Der Agent kann das Agenten-Repo nicht lesen:** Er sagt es sofort. Lade `playbook.md` und den Ordner `templates/` (bei and: `tools/`) aus dem Repo herunter und haenge sie im Chat an.
- **Der Agent kann nicht ins Projekt-Repo schreiben:** Ausweichweg aus [Kapitel 2](02-github-quickstart.md).
- **Falsche Version:** Der Prompt muss den Tag aus dem Agenten-README nennen. Kopiere den Prompt neu.
