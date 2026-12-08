# 3a. Einrichtung in Perplexity

In Perplexity heisst die Projektumgebung **Space**. Du richtest drei Spaces ein, einen je Agent.

Hinweis: Menuenamen aendern sich. Wo ein Pfad nicht sicher belegt ist, steht **PRUEFEN**. Suche dann nach dem genannten Stichwort.

## Einmalig: GitHub verbinden

1. In den Einstellungen den Bereich fuer **Connectors** (Verbindungen) oeffnen (PRUEFEN: genaue Bezeichnung je nach Tarif).
2. **GitHub** waehlen und mit deinem GitHub-Konto anmelden. Bei der Autorisierung nur die Repos freigeben, die du brauchst.
3. Pruefen, dass der Connector mit Schreibzugriff auf dein Projekt-Repo arbeitet (PRUEFEN).

## Pro Agent: Space anlegen

1. Neuen Space anlegen, Name z. B. `BRASSON ucg`, `BRASSON ans`, `BRASSON and`.
2. Im Feld fuer die **Anweisungen** (Instructions) den Prompt eintragen: Im Agenten-Repo die Datei `system-prompt.md` oeffnen (ucg, ans, and) und den Text **ab dem Wort ROLLE** kopieren. Der Prompt verweist selbst auf den korrekten Tag, nichts anpassen.
3. Im Space den **GitHub-Connector** aktivieren.

## Testen

Neuen Chat im Space starten und «Hallo» schreiben. Der Agent muss:

- seine Regeln aus dem Agenten-Repo lesen und die Version nennen koennen (ucg v1.0.0, ans v2.5.0, and v2.5.0),
- nach Profil, Projekt-Repo und Ziel-Branch fragen.

Kann er das Repo nicht lesen, sagt er es sofort. Dann: Fallback mit Datei-Anhaengen, siehe [Kapitel Fehlersuche](03-setup-claude.md#wenn-etwas-nicht-klappt).
