# BRASSON Anleitung (Deutsch)

Diese Anleitung richtet sich an Konfiguratoren von ActaNova, Business Analysten und Fachspezialisten. Ziel: die drei BRASSON-Agenten richtig einrichten und richtig anwenden.

Das Prinzip steht im [Haupt-README](../../README.md) (Englisch). Kurz: BRASSON ist eine Methode mit einem Satz KI-Agenten. Ein Agent ist ein Regelwerk in einem GitHub-Repo. Du lädst es in ein Projekt deines KI-Tools, arbeitest im Chat, und die Ergebnisse landen als Pull Request in deinem Projekt-Repo. Freigeben und mergen tust du.

## Der Weg

Use-Case-Doku (technologieneutral), danach ein bewusster **Plattform-Entscheid**, dann die Spezifikation für die gewählte Plattform und die Umsetzung. Heute ist der Pfad für ActaNova ausgearbeitet. Der Gesamtprozess ist bereit, auf weitere Technologien angewendet zu werden.

## Hilfe und Coaching mit KI

Kopiere diesen Prompt 1:1 in deinen KI-Chat, das ist dein `Kontaktor`: [Starter-Prompt: BRASSON mit KI-Coach kennenlernen](00-starter-prompt.md)

## Lesereihenfolge

1. [Voraussetzungen und Rollen](01-prerequisites.md)
2. [GitHub-Einstieg (Quick'n'Dirty)](02-github-quickstart.md)
3. Einrichtung je KI-Tool: [Perplexity](03-setup-perplexity.md), [ChatGPT](03-setup-chatgpt.md), [Claude](03-setup-claude.md)
4. [Anwendung der Kette](04-application.md)
5. [Übergang in DCMT](05-handover-dcmt.md)
6. [Versionen und Grenzen](06-versions-and-limits.md)
7. [Fehlersuche](07-troubleshooting.md)
8. [Übung: Mitarbeitereintritt im BAHT (Scriba)](08-exercise-onboarding.md)

Beispiel zum Anschauen: [Jenziner/baht-Zulassungen](https://github.com/Jenziner/baht-Zulassungen).

## Agenten und Repos

| Rolle | Agent | Repo | Aufgabe | Aktueller Tag |
|---|---|---|---|---|
| Scriba | scriba | [Jenziner/scriba](https://github.com/Jenziner/scriba) | Use-Case-Doku, technologieneutral | v1.1.0 |
| Mensor | an-mensor | [Jenziner/an-mensor](https://github.com/Jenziner/an-mensor) | ActaNova-Spezifikation | v2.6.0 |
| Machinator | an-machinator | [Jenziner/an-machinator](https://github.com/Jenziner/an-machinator) | ActaNova-Transportdateien (Excel) einer GeKonf | v2.6.0 |
| Kontaktor | kontaktor | [Jenziner/brasson](https://github.com/Jenziner/brasson) | Hilfe und Coaching | v1.0.0 |

