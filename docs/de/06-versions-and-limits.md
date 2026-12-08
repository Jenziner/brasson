# 6. Versionen und Grenzen

## Versionen

- Jeder Agent ist als Release mit Tag veröffentlicht. Stand Dezember 2026: ucg v1.0.0, ans v2.5.0, and v2.5.0.
- Der Systemprompt jedes Agenten verweist auf seinen Tag. Nimm den Prompt aus dem Agenten-Repo und passe nichts an.
- Dein Projekt-Repo hält die verwendete Version in den STATUS-Dateien fest (`docs/STATUS.md`, `spec/STATUS.md`, `code/STATUS.md`). Im Fortsetzungsmodus gilt diese Version. Auf eine neuere wechselt ein Agent nur auf deinen Wunsch und zeigt dir dann den Changelog.
- Wie neue Releases kommuniziert werden, ist noch offen. Bis dahin: In den Agenten-Repos auf GitHub «Watch» einstellen und dort Releases abonnieren, oder beim Autor nachfragen.

## Was BRASSON heute kann

Der Agent **Scriba (ucg)** ist technologieneutral. Er erarbeitet abgenommene Use-Case-Dokumentation und gilt für jede Zieltechnologie.

Die Agenten **Mensor (ans)** und **Machinator (and)** gelten nur für ActaNova. Heute abgedeckt, jeweils mit der Einschränkung der nächsten Abschnitte:

- Dossiertypen, Geschäftsarten und Zuordnungen
- Registerkarten, Fachdaten und Kataloge
- Stammdaten-Typen: Fachdatenobjekttypen, Aggregatsklassen und Verknüpfungsarten
- Gruppen und Prozesse in einer Minimalvariante
- Komponentenkonfiguration und Geschäftsobjektvorlagen
- Aktivierung der GeKonf (Zuordnung der Dossiertypen zur Ordnungsposition)

## Was noch nicht geht

**Diese Grenzen gelten für den ActaNova-Pfad (ans und and), nicht für ucg.** Stand: ans v2.5.0 und and v2.5.0.

| Bereich | Noch nicht möglich |
|---|---|
| Geschäftsobjekte | Eingänge, Ausgänge, Dokumente, weitere Stammdaten wie Personen und Organisationen |
| Prozesse | Befehlsaktivitäten, Schlaufen |
| Fachdaten | Aktivierungsbedingungen, Validierungsregeln, korrekte Ausdrücke bei berechneten Fachdaten |
| Allgemein | SEDEX, Organisationsverteiler, Expertensuchen |

## Ein ehrlicher Hinweis

Nicht alles, was der Agent anspricht, ist auch gut umgesetzt. Der Agent fragt zu einigen dieser Punkte durchaus Fragmente ab, etwa zu Aktivierungsbedingungen oder Befehlen in Prozessen. Die Umsetzung in den Transportdateien ist aber noch nicht tragfähig. Behandle solche Teile als Entwurf und plane sie in der manuellen Weiterentwicklung im DCMT ein. Was nicht in der Spezifikation steht, erzeugt Machinator nie.

**Befehlsaktivitäten** gelten generell als nicht umgesetzt: Berücksichtigt ist nur der Befehl `SetRecipient`, alle anderen Befehle sind nicht beschrieben. Auch wenn `SetRecipient` im Einzelfall funktionieren würde, plane Befehle nicht fest ein.

Weitere Erweiterungen entstehen aus echten Beispielexporten und werden mit einem Import getestet.
