# 5. Übergang in DCMT

Mit den Transportdateien von Machinator endet BRASSON. Die Geschäftskonfiguration (GeKonf) wird in ActaNova weiterentwickelt, im **DCMT** (Deployment und Change Management Tool). Das DCMT ist zugleich die Bibliothek aller GeKonf und stellt Entwicklungsumgebungen bereit.

## Ablauf

1. **Neue, leere GeKonf im DCMT anlegen.**
2. **Entwicklungsumgebung dieser GeKonf starten.**
3. **Die erzeugten Excel-Dateien aus `code/` importieren**, in der Reihenfolge der Nummern. Nach jeder Datei meldest du Erfolg oder Fehlermeldung im Machinator-Chat.
4. **Ergebnis festhalten** in `code/IMPORT-LOG.md`: Datum, Datei, Ausschnitt, Version von and, Ergebnis, Meldung, Ursache, Massnahme.
5. **Weiterentwicklung im DCMT.** Danach läuft der bisherige Entwicklungspfad im DCMT. Er ist nicht Teil dieser Anleitung. Details siehe GEVER-Wiki.

## Aktivierung

Die letzte Datei (`NN_Aktivierung`) ordnet die Dossiertypen der Ziel-Ordnungsposition zu. Ohne sie ist die GeKonf nicht benutzbar. Das Playbook von and sieht vor, dass der Konfigurator diese Datei nicht importiert, sondern ein Administrator, oder dass die Zuordnung von Hand eingestellt wird. In der Testumgebung gehört dieser Schritt zur Person mit den nötigen Berechtigungen. Transport und Aktivierung in der Produktion braucht einen Admin vom Betrieb und liegt ausserhalb dieser Anleitung.

## Was beim Import zu beachten ist

- Importiere immer in der Reihenfolge der Nummern. Abhängige Dateien (Fachdaten, Prozesse, Vorlagen) setzen voraus, dass die vorherigen Dateien importiert sind.
- Ein erneuter Import ersetzt keine Objekte, die in einem Prozess nicht mehr vorkommen, und Objekte mit geändertem Pfad erhalten eine neue ID. Wird ein Prozess angepasst, entfernst du die bisherige Vorlage im Testsystem oder verwendest eine neue.
- Ein erneuter Import kann Werte überschreiben, die in der Spezifikation stehen. Belegt ist das für Komponentenkonfigurationen. Prüfe bei anderen Objekten im Test, bevor du von Hand nachgebesserte Stellen neu importierst.
- Bestehende Prozessvorlagen und Ordnungspositionen werden nicht transportiert. Sie müssen im Zielsystem vorhanden sein.

## Fehler beim Import

Teile die Fehlermeldung dem Machinator-Chat mit. Er ordnet sie in eine von drei Klassen ein:

| Klasse | Ursache | Wer behebt es |
|---|---|---|
| A | Generator oder Schema | Korrektur im Repo `and`, neue Version, dann im Projekt aktualisieren |
| B | Spezifikation | Rückfrage an Mensor, danach neue Erzeugung |
| C | Umgebung oder Daten (z. B. Prozessvorlage fehlt, Ordnungsposition nicht gefunden, Rechte) | Du klärst es, das Log bleibt als Beleg |

Die Excel-Dateien änderst du dabei nie von Hand.
