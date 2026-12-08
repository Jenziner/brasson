# 1. Voraussetzungen und Rollen

## Wer macht was

| Agent | Typische Person | Bemerkung |
|---|---|---|
| Scriba (ucg) | Fachspezialist, optional mit Business Analyst | Fachlich abgenommene Use Cases |
| Mensor (ans) | Fachspezialist mit guten ActaNova-Kenntnissen, mit aktiver Unterstützung des Business Analysten | Entscheide über das Wie in ActaNova |
| Machinator (and) | Business Analyst oder Konfigurator | Der Konfigurator macht danach den Feinschliff |

Tests in ActaNova (Import in eine Testumgebung) macht, wer dort die Berechtigungen hat. Die Aktivierung (letzte Transportdatei, Phase 3) gehört in der Testumgebung zu dieser Person. Das Playbook von and sieht dafür den Administrator vor: Der Konfigurator importiert die Aktivierungsdatei nicht, der Administrator importiert sie oder stellt die Zuordnung von Hand ein. Transport und Aktivierung in der Produktion braucht einen Admin vom Betrieb und ist **nicht Teil dieser Anleitung**.

## Was du brauchst

1. **Ein KI-Tool** mit Projekten bzw. Spaces und GitHub-Anbindung: Perplexity, ChatGPT oder Claude. Pro Agent richtest du eine eigene Projektumgebung ein (drei insgesamt). Siehe Kapitel 3.
2. **Ein GitHub-Konto.** Für den ersten Test genügt ein privates Konto. Einstieg: [Kapitel 2](02-github-quickstart.md).
3. **Ein Projekt-Repo** pro Fachanwendung. Es nimmt die Ergebnisse aller drei Agenten auf (`docs/`, `spec/`, `code/`, `tools/`, `.github/workflows/`).
4. **Unklassifizierte Daten.** Nach Schweizer Datenschutz dürfen nur unklassifizierte Inhalte in KI-Chats und in das Repo. Im Zweifel: nicht verwenden.
5. **Eine ActaNova-Testumgebung** für den Import-Test (nur für den dritten Agenten).

## Das Projekt-Repo beschaffen

Die Agenten legen **nie** ein Repo an. Das tut ein Mensch.

- **Test im privaten Bereich:** Du legst auf github.com selbst ein neues Repo an (privat oder öffentlich, nur unklassifizierte Inhalte) und initialisierst es mit einer README-Datei.
- **Produktiv, im Bereich der Swiss Government (github.com/swiss):** Dort haben Projektmitarbeitende keine Berechtigung, Repos selbst anzulegen. Das Repo wird auf Anfrage eingerichtet: Mail von einer offiziellen Verwaltungsadresse an opensource@bk.admin.ch, mit Angabe des GitHub-Benutzernamens. Danach wirst du für das Repo berechtigt. Der genaue Ablauf wird noch abgeklärt. Wer das produktiv nutzen will, meldet sich vorher beim Autor dieser Anleitung.

Hintergrund: Ergebnisse sollen im Sinne der Open-Source-Strategie des Bundes (EMBAG) veröffentlicht werden.

## Sicherheitsregeln

- Keine Passwörter, Schlüssel oder Tokens in Chats, Specs oder Repos. Die Agenten stoppen, wenn Geheimnisse in einer Konfiguration landen würden.
- Gib der GitHub-Anbindung nur Zugriff auf die Repos, die der Agent braucht (Projekt-Repo und die Agenten-Repos).
- KI-Ergebnisse sind Entwürfe. Du prüfst, gibst frei und mergst.
