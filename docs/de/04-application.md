# 4. Anwendung der Kette

Reihenfolge: **Scriba** (Use Cases), dann der **Plattform-Entscheid**, dann **Mensor** (Spezifikation) und **Machinator** (Transportdateien). Jeder Agent läuft in seinem eigenen Space bzw. Projekt (Kapitel 3). Alle Ergebnisse landen im selben Projekt-Repo.

## Grundablauf eines Chats (gilt für alle drei Agenten)

1. **Neuen Chat starten** und «Hallo» schreiben. Der Agent erklärt den Ablauf in wenigen Sätzen.
2. **Profil und Kontext angeben.** Der Agent fragt (höchstens fünf Fragen auf einmal) nach deiner Rolle, deinem Niveau, der Sprache, Du oder Sie, wer fachlich freigibt, dem Projekt-Repo (`owner/name`) und dem Ziel-Branch. Als Niveau wählst du «Profi», «Fachexperte» (kennt das Fach, nicht die Methode) oder «Neuling». Je nach Niveau fragt der Agent in Alltagssprache und mit Beispielen.
3. **Der Agent liest zuerst die Regeln** aus seinem Repo (gepinnter Tag) und, falls vorhanden, die STATUS-Datei im Projekt-Repo. Existiert sie, setzt er dort fort.
4. **Arbeit in Phasen mit Gates.** Der Fortschritt steht am Anfang jeder Antwort. Es geht nur weiter, wenn du im Chat ausdrücklich freigibst. Was der Agent annimmt, kennzeichnet er als «ASSUMPTION». Du bestätigst oder verwirfst es.
5. **Entwurf zuerst im Chat.** Erst nach deiner Freigabe schreibt der Agent einen Pull Request. Vorher bestätigst du Repo, Branch und Dateiliste.
6. **Du prüfst den PR und mergst ihn** (Kapitel 2). Rote automatische Prüfungen klärst du vor dem Merge.
7. **Ende:** Der Chat endet, wenn der vereinbarte Ausschnitt freigegeben und gemergt ist. Der Agent hält «Next session» in der STATUS-Datei fest.

Wird ein Vorhaben zu gross (mehr als etwa 20 Nachrichten), schlägt der Agent Teil-Chats mit fertigen Start-Prompts vor. Du entscheidest.

## Schritt 1: Scriba

**Wer:** Fachspezialist, optional mit Business Analyst.
**Ziel:** Eine abgenommene Use-Case-Dokumentation für EINE Fachanwendung, technologieneutral.

Phasen: Profil, Intake, Vision, Requirements, Entity-Modell, Diagramm, je Use Case, Test Cases, Spec-Review. Scriba arbeitet pro Use Case rückwärts: vom Ergebnis zum Auslöser. Er fragt früh: «Was wäre in zwölf Monaten ein Erfolg, auch wenn der heutige Ablauf ganz anders aussieht?» Bei Fachexperten und Neulingen gibst du zuerst eine Lesefassung frei, eine kurze Geschichte in Alltagssprache mit Beispielfällen. Die formale Prüfung läuft im Hintergrund.

Regel für Use Cases: keine Technik, keine Bildschirmmechanik. Was ein Stakeholder beobachten kann, steht drin. Wie das System es erreicht, nicht. Technische Vorgaben sind nur als Constraint in den Requirements erlaubt.

**Ergebnis im Projekt-Repo:** `docs/` mit STATUS, Vision, Requirements, Entity-Modell, Use-Case-Diagramm (zweifach: `use_cases.puml` und Mermaid in `use_cases.md`), Use Cases (`UC-XXX-...`), Test Cases (`TC-XXX-...`) und `spec-review.md`. Im ersten PR kopiert Scriba `tools/spec_check.py` und die Action `spec-check.yml` ins Projekt. Die Action prüft bei jedem PR formale Vollständigkeit.

**Fertig, wenn:** alle Use Cases den Status «Approved» haben (nur nach deinem «freigegeben» im Chat), der Spec-Check grün ist und alles gemergt ist.

## Der Plattform-Entscheid

Nach der Use-Case-Doku entscheidest du bewusst, auf welcher Technologie umgesetzt wird. Das ist kein Agent, sondern deine Entscheidung. Leitfragen:

- Wo soll die Fachaufgabe künftig ausgeführt werden, und gibt es schon ein Zielsystem?
- Genügt die Konfiguration einer bestehenden Plattform, oder braucht es Individualcode?
- Welche Vorgaben aus den Requirements (Constraints) schränken die Wahl ein?

Halte den Entscheid schriftlich fest, zum Beispiel im README des Projekt-Repos. Eine feste Vorlage gibt es noch nicht. **Heute gibt es Agenten nur für den Pfad ActaNova.** Für andere Plattformen stehen noch keine Agenten bereit.

## Schritt 2: ActaNova-Mensor

**Wer:** Fachspezialist mit guten ActaNova-Kenntnissen, mit aktiver Unterstützung des Business Analysten.
**Ziel:** Aus der abgenommenen Use-Case-Doku eine ActaNova-Spezifikation: was wird wie umgesetzt, und warum.

Im Intake gibst du den Konfigurationskontext an: Departement-Kürzel, Amt-Kürzel, GeKonf-Name und GeKonf-Kürzel (nur Buchstaben und Ziffern), das scriba-Repo und die Version der Use-Case-Doku, die Sprachen der Bezeichnungen und vorhandene Prozessvorlagen. Später fragt Mensor nach der Ziel-Ordnungsposition (TransportID im Zielsystem), das ist bei der Entwicklungsinstanz anders als in der Produktionsinstanz.

Mensor arbeitet in Runden, die sich gegenseitig ändern dürfen: Register, Geschäfte, Struktur, Fachdaten, Prozesse, Konfiguration und Vorlagen. Zwei Mechanismen sind wichtig:

- **Rückfragen:** Widerspricht die Use-Case-Doku dem ActaNova-Denkmodell, ändert Mensor die Use-Case-Doku nie selbst. Er schreibt eine Rückfrage in `spec/rueckfragen.md`. Änderungen an den Use Cases laufen in einem neuen Scriba-Chat.
- **Entscheidungsprotokolle:** Jede Strukturentscheidung bekommt ein Protokoll (`spec/entscheidungen/ENT-XXX-...`) mit mindestens zwei Optionen, einer SWOT je Option, einer Empfehlung und deinem Entscheid mit Begründung. Der Status «Entschieden» gilt erst nach deinem «entschieden».

Mensor rät nichts. Fehlt ihm ActaNova-Wissen, fragt er nach. Technische IDs, etwa die Konfigurationstyp-ID einer Komponente, liefert immer du. Passwörter und Schlüssel gehören nie in die Spezifikation.

**Ergebnis im Projekt-Repo:** `spec/` mit `kontext.yaml`, `typen.yaml`, `STATUS.md`, `rueckfragen.md`, `entscheidungen/`. Im ersten PR kopiert Mensor `tools/an-mensor_check.py` und die Action `an-mensor-check.yml`.

**Fertig, wenn:** der vereinbarte Ausschnitt entschieden, gemergt und für Machinator bereit ist.

## Schritt 3: ActaNova-Machinator

**Wer:** Business Analyst oder Konfigurator. Der Konfigurator macht danach den Feinschliff.
**Ziel:** Importierbare Transportdateien (Excel) einer Geschäftskonfiguration aus der entschiedenen Spezifikation.

Machinator prüft zuerst, ob alles bereit ist: `kontext.yaml` vollständig, alle Entscheidungen des Ausschnitts entschieden, keine offene Rückfrage dazu. Sonst geht es zurück zu Mensor. Machinator erfindet keine Struktur. Lücken meldet er dir als Rückmeldung an Mensor.

Die Dateien entstehen durch ein Skript (`tools/build_transport.py`), nicht durch die KI selbst. Die GitHub-Action führt es bei jedem PR aus und legt die nummerierten Dateien `code/NN_*.xlsx` auf den PR-Branch. Der Chat stellt sie zusätzlich als Download bereit und zeigt eine Tabelle der erzeugten Zeilen. **Die Excel-Dateien werden nie von Hand korrigiert.** Fehler behebst du in der Spezifikation, im Schema oder im Generator.

Die Importreihenfolge entspricht den Nummern: Gruppen, Komponentenkonfiguration, Kataloge, Fachdaten-Kataloge, Fachdaten, Prozess, Zuordnungen, Geschäftsobjektvorlagen und zuletzt die Aktivierung. Wie der Import abläuft, steht in [Kapitel 5](05-handover-dcmt.md). Jedes Importergebnis hältst du in `code/IMPORT-LOG.md` fest (Machinator hilft dabei).

**Fertig, wenn:** der Ausschnitt erzeugt, importiert (oder bewusst nicht importiert), im Log festgehalten und gemergt ist.

## Arbeiten in Durchstichen

Spezifiziere und erzeuge nicht alles auf einmal. Wähle einen kleinen, durchgängigen Ausschnitt, bringe ihn von der Use-Case-Doku bis zum erfolgreichen Import und erweitere dann. So bleibt jede PR überschaubar, und Fehler zeigen sich früh.

## Aufbau des Projekt-Repos

```
.github/workflows/   Actions (spec-check, an-mensor-check, build-transport)
docs/                Use-Case-Doku (Scriba)
spec/                Spezifikation (Mensor)
code/                Code und Transportdateien, STATUS.md und IMPORT-LOG.md (Machinator)
tools/               Skripte (spec_check.py, an-mensor_check.py, build_transport.py, schema/)
README.md
```

Ein gutes Beispiel ist [Jenziner/baht-Zulassungen](https://github.com/Jenziner/baht-Zulassungen).
