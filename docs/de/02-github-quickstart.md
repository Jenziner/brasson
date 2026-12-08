# 2. GitHub-Einstieg (Quick'n'Dirty)

Kein GitHub-Kurs, nur das, was du für BRASSON brauchst. Wer Git schon kennt, überspringt dieses Kapitel.

## Begriffe

| Begriff | Bedeutung |
|---|---|
| Repository (Repo) | Projektordner mit Verlauf aller Änderungen |
| Branch | Arbeitskopie, in der Änderungen entstehen, ohne den Hauptstand (`main`) zu verändern |
| Commit | Gespeicherte Änderung mit Kommentar |
| Pull Request (PR) | Vorschlag, einen Branch in `main` zu übernehmen. Hier schaust du die Änderungen an |
| Merge | Der Vorschlag wird übernommen. Das machst du, nicht die KI |
| Tag / Release | Markierte, stabile Version, z. B. `v2.5.0` |

## In 5 Schritten

1. **Konto anlegen** auf github.com. Für den Test mit privater Mailadresse. Zwei-Faktor-Anmeldung einschalten.
2. **Repo anlegen:** Oben rechts das Plus-Symbol, dann neues Repository. Name und Sichtbarkeit wählen und die Option zum Anlegen einer README-Datei aktivieren. Ein leeres Repo ohne Startdatei ist für die Agenten unbrauchbar, weil dort noch kein Branch existiert.
3. **KI-Chat arbeiten lassen.** Der Agent schlägt vor, welche Dateien er in welchen Branch schreibt, und fragt vorher um Bestätigung.
4. **Pull Request prüfen:** Im Repo den Reiter für Pull Requests öffnen, den PR wählen und im Reiter für geänderte Dateien lesen, was neu ist. Grüne Zeilen sind neu, rote entfernt. Bei den Agenten laufen zusätzlich automatische Prüfungen (Actions). Ein rotes Kreuz heisst: zuerst klären, dann mergen.
5. **Mergen:** Wenn alles stimmt, den PR zusammenführen. Danach liegt der Stand auf `main`, und der nächste Chat liest ihn.

## Wenn die KI nicht schreiben darf

Nicht jede Anbindung erlaubt Schreibzugriff (siehe Kapitel 3). Dann ist das der Ausweichweg:

1. Der Agent zeigt die Dateien im Chat oder stellt sie als Download bereit.
2. Im Repo einen neuen Branch anlegen (Auswahl der Branches, Namen eingeben).
3. Dateien über die Weboberfläche hochladen oder neu anlegen und mit einem Kommentar speichern.
4. Pull Request eröffnen und wie oben prüfen und mergen.

## Merkregeln

- Der Agent mergt nie ohne dein ausdrückliches Ja.
- Hauptstand (`main`) nie direkt bearbeiten, immer über Branch und PR.
- Die Version eines Agenten ist im Repo als Tag markiert. Die Projekt-Repos halten die verwendete Version in ihren STATUS-Dateien fest.
