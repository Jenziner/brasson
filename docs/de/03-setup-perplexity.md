# 3a. Einrichtung in Perplexity

In Perplexity heisst die Projektumgebung **Space**. Du richtest drei Spaces ein, einen je Agent.

Hinweis: Menünamen ändern sich. Wo ein Pfad nicht sicher belegt ist, steht **PRÜFEN**. Suche dann nach dem genannten Stichwort.

## Einmalig: GitHub verbinden

1. In den Einstellungen den Bereich für **Connectors** (Verbindungen) öffnen (PRÜFEN: genaue Bezeichnung je nach Tarif).
2. **GitHub** wählen und mit deinem GitHub-Konto anmelden. Bei der Autorisierung nur die Repos freigeben, die du brauchst.
3. Prüfen, dass der Connector mit Schreibzugriff auf dein Projekt-Repo arbeitet (PRÜFEN).

## Pro Agent: Space anlegen

1. Neuen Space anlegen, Name z. B. `BRASSON Scriba`, `BRASSON Mensor`, `BRASSON Machinator`.
2. Im Feld für die **Anweisungen** (Instructions) den Prompt eintragen: Im Agenten-Repo die Datei `system-prompt.md` öffnen (ucg, ans, and) und den Text **ab dem Wort ROLLE** kopieren. Der Prompt verweist selbst auf den korrekten Tag, nichts anpassen.
3. Im Space den **GitHub-Connector** aktivieren.

## Testen

Neuen Chat im Space starten und «Hallo» schreiben. Der Agent muss:

- seine Regeln aus dem Agenten-Repo lesen und die Version nennen können (ucg v1.0.0, ans v2.5.0, and v2.5.0),
- nach Profil, Projekt-Repo und Ziel-Branch fragen.

Kann er das Repo nicht lesen, sagt er es sofort. Dann: Fallback mit Datei-Anhängen, siehe [Wenn etwas nicht klappt](03-setup-claude.md#wenn-etwas-nicht-klappt).
