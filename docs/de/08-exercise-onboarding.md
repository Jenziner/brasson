# 8. Übung: Mitarbeitereintritt im BAHT (Scriba)

Diese Übung führt dich mit dem Agenten **Scriba (ucg)** durch einen kleinen, fiktiven Fall. Sie zeigt das Vorgehen. Musterergebnisse gibt es noch nicht, die Übung wird später ausgebaut. Der Fall ist bewusst technologieneutral: Du brauchst weder ActaNova-Kenntnisse noch eine ActaNova-Umgebung.

## Der Fall

Das fiktive Bundesamt für Hoch- und Tiefsee (BAHT) will, dass ein Mitarbeitereintritt geordnet abläuft: Die vorgesetzte Person meldet den Eintritt, der Personaldienst prüft und gibt frei, der IT-Support stellt den Arbeitsplatz bereit. Jede Unternehmung kennt diesen Ablauf. Daten und Namen sind frei erfunden und unklassifiziert.

| UC | Name | Primary Actor |
|---|---|---|
| UC-001 | Eintritt melden | Vorgesetzte Person |
| UC-002 | Eintritt prüfen und freigeben | Personaldienst |
| UC-003 | Arbeitsplatz bereitstellen | IT-Support |

Drei Use Cases sind für eine Übung bewusst wenig. Das Playbook von Scriba rechnet bei kleinen Diensten mit etwa vier bis acht und verlangt, dass der Chat eine Abweichung begründet und du sie freigibst. Das ist ein Teil der Übung.

## Zwei Varianten

| Variante | Umfang | Aufwand (grob) |
|---|---|---|
| Kurz | Fundament (Vision, Requirements, Entity-Modell, Diagramm) und UC-001 | 12 bis 16 Nachrichten |
| Voll | alle drei Use Cases, Test Cases und Review | 25 bis 30 Nachrichten, der Chat schlägt wahrscheinlich Teil-Chats vor |

Die Werte sind Faustwerte aus dem Playbook von Scriba (Fundament 8 bis 10 Nachrichten, je Use Case 4 bis 6, Test Cases und Review 3 bis 5).

## Vorbereitung

1. Ein Test-Repo auf github.com anlegen, mit README-Datei (Kapitel 2), zum Beispiel `baht-mitarbeitereintritt`. Nur unklassifizierte, fiktive Daten.
2. Den Space bzw. das Projekt für Scriba einrichten (Kapitel 3) und die Verbindung zu GitHub prüfen.
3. Neuen Chat starten und «Hallo» schreiben.

## Eckdaten für deine Antworten

Diese Angaben sind frei erfunden. Gib sie nur preis, wenn der Chat danach fragt. Du darfst sie anpassen.

- **Amt:** BAHT, etwa 200 Mitarbeitende.
- **Auslöser:** Die vorgesetzte Person meldet einen Eintritt frühestens 60 und spätestens 20 Arbeitstage vor dem Eintrittsdatum. Die Fristen sind konfigurierbar.
- **Angaben der Meldung:** Name, Vorname, Funktion, Organisationseinheit, Eintrittsdatum, Beschäftigungsgrad, vorgesetzte Person, Arbeitsort.
- **Prüfung durch den Personaldienst:** Die Stelle ist bewilligt, das Eintrittsdatum ist zulässig, die Angaben sind vollständig. Ergebnis: freigegeben oder zurückgewiesen mit Begründung.
- **Arbeitsplatz:** Notebook, Benutzerkonto, E-Mail-Adresse und Zutrittsberechtigung. Bereitstellung bis spätestens einen Arbeitstag vor Eintritt.
- **Beispielperson:** Frau Muster, Sachbearbeiterin, Sektion Seeverkehr, Eintritt 1. März.
- **Stakeholder:** die eintretende Person (will am ersten Tag arbeiten können), die vorgesetzte Person, der Personaldienst und der IT-Support.

## Ablauf

1. **Profil.** Beispielantwort: «Ich bin Fachspezialist im Personaldienst des BAHT, Niveau Fachexperte, Gespräch und Dokumente Deutsch, Du. Ich gebe fachlich frei, die formale Prüfung mache ich auch. Projekt-Repo: `<dein-konto>/baht-mitarbeitereintritt`, Branch `main`. Greenfield, keine Dokumente vorhanden.» Als Fachexperte erlebst du die Lesefassung vor jeder Freigabe.
2. **Aufwandschätzung.** Prüfe die Schätzung des Chats und wähle Variante Kurz oder Voll.
3. **Vision.** Gib in eigenen Worten an, wozu der Ablauf dient. Der Chat schlägt eine Vision vor. Prüfe, ob sie dein Ziel trifft, und gib frei.
4. **Requirements.** Der Chat erfasst funktionale Anforderungen (FR), nichtfunktionale (NFR) und Randbedingungen (C). Fristen und Beträge gehören nur hier hin, nicht in die Use Cases.
5. **Entity-Modell und Diagramm.** Achte darauf, dass jede Information genau einmal steht.
6. **Use Case je Ziel.** Der Chat arbeitet rückwärts: Ergebnis, Schaden bei Scheitern, Stakeholder, Prüfungen und Regeln, Hauptszenario, Auslöser, Alternativen. Lies die Lesefassung, antworte «stimmt so» oder korrigiere.
7. **Test Cases und Review** (nur Variante Voll). Der Chat leitet Testfälle aus den Abläufen ab und weist die Prüfung der Dokumente aus.
8. **Pull Request.** Der Chat zeigt Repo, Branch und Dateiliste und fragt vor jedem Schreiben. Prüfe den PR (Kapitel 2), kontrolliere die automatische Prüfung (Spec-Check) und merge.

## Woran du erkennst, dass es gut läuft

- Der Fortschritt steht am Anfang jeder Antwort.
- Der Chat fragt nach, statt zu erfinden, und markiert Annahmen als «ASSUMPTION».
- Jeder Use Case hat ein Ergebnis, Mindestgarantien bei Abbruch und höchstens neun Schritte im Hauptszenario.
- Es gibt keine Technikbegriffe in den Use Cases.

## Typische Stolpersteine

- Du beschreibst Bildschirme («Dropdown, Button, Mail»). Formuliere das Ziel und das beobachtbare Ergebnis. Wie es technisch geschieht, ist nicht Teil des Use Case.
- Du nennst die Frist in jedem Use Case. Der Wert steht nur einmal in den Requirements oder Constraints.
- Du übergehst Fehlerfälle. Frage dich pro Prüfung: Was passiert, wenn sie scheitert?
- Du gibst frei, ohne die Lesefassung zu lesen. Freigabe bedeutet, dass du es so abnehmen würdest.

## Auswertung

Am Ende solltest du im Test-Repo Folgendes sehen:

- `docs/` mit `STATUS.md`, Vision, Requirements, Entity-Modell und Use-Case-Diagramm (als PlantUML und als Mermaid).
- Je Use Case eine Datei `docs/use_cases/UC-XXX-<name>.md` (Variante Voll: alle drei, Variante Kurz: UC-001).
- `tools/spec_check.py` und `.github/workflows/spec-check.yml`, mit grüner Prüfung am PR.
- In `STATUS.md` die verwendete Version von Scriba.

Notiere, wo der Chat etwas falsch verstanden hat oder wo dir eine Regel gefehlt hat. Solche Rückmeldungen sind der wichtigste Beitrag zur Verbesserung der Agenten (Kapitel 7).

## Fortsetzung (geplant)

In einer nächsten Stufe führt dieselbe Geschichte durch Mensor und Machinator: Departement für Tests (DFT), Amt BAHT, GeKonf «Mitarbeitereintritt» mit dem Kürzel MAEIN. Die Grenzen aus [Kapitel 6](06-versions-and-limits.md) gelten dann. Eine eintretende Person würde zum Beispiel nur als Fachdaten am Dossier abgebildet, nicht als Stammdatenobjekt. Diese Stufe folgt in einer späteren Ausbaustufe der Anleitung.
