# 2. GitHub-Einstieg (Quick'n'Dirty)

Kein GitHub-Kurs, nur das, was du fuer BRASSON brauchst. Wer Git schon kennt, ueberspringt dieses Kapitel.

## Begriffe

| Begriff | Bedeutung |
|---|---|
| Repository (Repo) | Projektordner mit Verlauf aller Aenderungen |
| Branch | Arbeitskopie, in der Aenderungen entstehen, ohne den Hauptstand (`main`) zu veraendern |
| Commit | Gespeicherte Aenderung mit Kommentar |
| Pull Request (PR) | Vorschlag, einen Branch in `main` zu uebernehmen. Hier schaust du die Aenderungen an |
| Merge | Der Vorschlag wird uebernommen. Das machst du, nicht die KI |
| Tag / Release | Markierte, stabile Version, z. B. `v2.5.0` |

## In 5 Schritten

1. **Konto anlegen** auf github.com. Fuer den Test mit privater Mailadresse. Zwei-Faktor-Anmeldung einschalten.
2. **Repo anlegen:** Oben rechts das Plus-Symbol, dann neues Repository. Name, Sichtbarkeit waehlen und die Option zum Anlegen einer README-Datei aktivieren. Ein leeres Repo ohne Startdatei ist fuer die Agenten unbrauchbar, weil dort noch kein Branch existiert.
3. **KI-Chat arbeiten lassen.** Der Agent schlaegt vor, welche Dateien er in welchen Branch schreibt, und fragt vorher um Bestaetigung.
4. **Pull Request pruefen:** Im Repo den Reiter fuer Pull Requests oeffnen, den PR waehlen, im Reiter fuer geaenderte Dateien lesen, was neu ist. Gruene Zeilen sind neu, rote entfernt. Bei den Agenten laufen zusaetzlich automatische Pruefungen (Actions). Ein rotes Kreuz heisst: zuerst klaeren, dann mergen.
5. **Mergen:** Wenn alles stimmt, den PR zusammenfuehren. Danach liegt der Stand auf `main`, und der naechste Chat liest ihn.

## Wenn die KI nicht schreiben darf

Nicht jede Anbindung erlaubt Schreibzugriff (siehe Kapitel 3). Dann ist das der Ausweichweg:

1. Der Agent zeigt die Dateien im Chat oder stellt sie als Download bereit.
2. Im Repo einen neuen Branch anlegen (Auswahl der Branches, Namen eingeben).
3. Dateien ueber die Weboberflaeche hochladen oder neu anlegen und mit einem Kommentar speichern.
4. Pull Request eroeffnen und wie oben pruefen und mergen.

## Merkregeln

- Der Agent mergt nie ohne dein ausdrueckliches Ja.
- Hauptstand (`main`) nie direkt bearbeiten, immer ueber Branch und PR.
- Die Version eines Agenten ist im Repo als Tag markiert, die Projekt-Repos halten die verwendete Version in ihren STATUS-Dateien fest.
