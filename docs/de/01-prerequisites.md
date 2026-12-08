# 1. Voraussetzungen und Rollen

## Wer macht was

| Agent | Typische Person | Bemerkung |
|---|---|---|
| ucg | Fachspezialist, optional mit Business Analyst | Fachlich abgenommene Use Cases |
| ans | Fachspezialist mit guten ActaNova-Kenntnissen, mit aktiver Unterstuetzung des Business Analysten | Entscheide ueber das Wie in ActaNova |
| and | Business Analyst oder Konfigurator | Der Konfigurator macht danach den Feinschliff |

Tests in ActaNova (Import in eine Testumgebung) macht, wer dort die Berechtigungen hat. Die Aktivierung (letzte Transportdatei, Phase 3) wird im Test von der Person mit Testberechtigung importiert. Transport und Aktivierung in der Produktion braucht einen Admin vom Betrieb und ist **nicht Teil dieser Anleitung**.

## Was du brauchst

1. **Ein KI-Tool** mit Projekten bzw. Spaces und GitHub-Anbindung: Perplexity, ChatGPT oder Claude. Pro Agent richtest du eine eigene Projektumgebung ein (drei insgesamt). Siehe Kapitel 3.
2. **Ein GitHub-Konto.** Fuer den ersten Test genuegt ein privates Konto. Einstieg: [Kapitel 2](02-github-quickstart.md).
3. **Ein Projekt-Repo** pro Fachanwendung. Es nimmt die Ergebnisse aller drei Agenten auf (`docs/`, `spec/`, `code/`, `tools/`, `.github/workflows/`).
4. **Unklassifizierte Daten.** Nach Schweizer Datenschutz duerfen nur unklassifizierte Inhalte in KI-Chats und in das Repo. Im Zweifel: nicht verwenden.
5. **Eine ActaNova-Testumgebung** fuer den Import-Test (nur fuer den dritten Agenten).

## Das Projekt-Repo beschaffen

Die Agenten legen **nie** ein Repo an. Das tut ein Mensch.

- **Test im privaten Bereich:** Du legst auf github.com selbst ein neues Repo an (privat oder oeffentlich, nur unklassifizierte Inhalte) und initialisierst es mit einer README-Datei.
- **Produktiv, im Bereich der Swiss Government (github.com/swiss):** Dort haben Projektmitarbeitende keine Berechtigung, Repos selbst anzulegen. Das Repo wird auf Anfrage eingerichtet: Mail von einer offiziellen Verwaltungsadresse an opensource@bk.admin.ch, mit Angabe des GitHub-Benutzernamens. Danach wirst du fuer das Repo berechtigt. Der genaue Ablauf wird noch abgeklaert. Wer das produktiv nutzen will, meldet sich vorher beim Autor dieser Anleitung.

Hintergrund: Ergebnisse sollen im Sinne der Open-Source-Strategie des Bundes (EMBAG) veroeffentlicht werden.

## Sicherheitsregeln

- Keine Passwoerter, Schluessel oder Tokens in Chats, Specs oder Repos. Die Agenten stoppen, wenn Geheimnisse in einer Konfiguration landen wuerden.
- Gib der GitHub-Anbindung nur Zugriff auf die Repos, die der Agent braucht (Projekt-Repo und die Agenten-Repos).
- KI-Ergebnisse sind Entwuerfe. Du prueftst, gibst frei und mergst.
