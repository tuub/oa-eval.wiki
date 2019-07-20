Vorgehen Berliner Open-Access-Monitoring:

* Abfrage + Export externe Datenbanken
* Zusammenführung der Daten + API-Abfragen mit Python-Skript (RIS-Dateien vorab prüfen + ggf. RIS-Konfig. anpassen) -> ausführliche Anleitung s. [Manual](https://github.com/tuub/oa-eval/blob/master/manual.pdf) => Skript gibt .txt aus (tab-separiert)
* **weitere Datenaggregation und -bereinigung überwiegend mit [OpenRefine](http://openrefine.org) -> ausführliche Beschreibung auf dieser Seite** (s. auch [Überblick Datenbereinigung](https://github.com/tuub/oa-eval/wiki/Data-cleaning))

**Hinweise allgemein**

* siehe auch [Datendokumentation von 2017](http://dx.doi.org/10.14279/depositonce-7867): Datei "OABerlin_2017_data-description.pdf"
* Hilfsspalten definieren für Bearbeitungsnotizen (diese z.T. später in Ausgabe in Spalte 'notes')
* Titel, die bei späterer Auswertung nicht berücksichtigt werden sollen, nicht sofort löschen - sondern markieren ("star" oder "flag") - später kann danach gefiltert werden, um etwa nur nicht-markierte Einträge zu exportieren oder markierte Einträge en bloc zu löschen
* bestimmte Schritte kann man sicher cleverer lösen, hier nur Beschreibung zum bisherigen Vorgehen
* Wie ist vorliegende Dokumentation zu lesen? Allgemeines in Listenform; Anweisungen zur Ausführung einzelner Schritte in OR GUI nach Muster:

**DOI** -> Add column by fetching URLs -> **UPW**

* **Wichtig**: `Throttle delay 1000 ms`
* **Wichtig**: `On error: store error`

```
CODE xyz
```

= am Anfang (fett markiert) die jeweilige Spalte, für die eine Aktion ausgeführt werden soll; es folgen Einzelschritte, die über die GUIe auszuführen sind (mit Pfeil markiert). Ist eine neue Spalte anzulegen: neuer Spaltenname (fett markiert). Sind für Ausführung weitere Infos relevant: ebenfalls in Listenform. Darunter folgt Code-Block, der auszuführen ist. In einigen Fälle darunter Beispiele für die zu erwartete Ausgabe in Listenform. (siehe auch [Intro OpenRefine, GREL, Jython](https://github.com/tuub/oagreenservice/blob/master/intro-OR-GREL-jython.md))

# Vorarbeiten Excel

* Daten können theoretisch direkt in OR importiert werden - ABER: 1. Laden TXT dauert sehr lang, mitunter werden Felder nicht korrekt geparsed; 2. mitunter fehlen Angaben zu author (1. Spalte), Zeilen dann wegen row/record modus in OR nicht o.W. sicht/bearbeitbar
* Empfehlung: Vorarbeiten Excel 2016 (z.T. mit PowerQuery) gut lösbar
* Abfrage mit PowerQuery für "allPubs.txt"
  -  Excel öffnen -> Reiter 'Daten' -> 'Neue Abfrage': aus Datei... -> Abfrage bearbeiten: alle Spalten als Typ 'Text', 1. Zeile als Spaltennamen
  - 'index' als 1. Spalte neu anlegen + Index pro Zeile setzen
  - 'edit' als 2. Spalte neu anlegen (zunächst leer)
  - Ergebnis laden, dann weiter ohne Power Query
* Datenbanken SciFinder, InSpec indexieren auch arXiv-Preprints - reine Preprints jedoch nicht Teil der Untersuchung => rausfiltern: Spalte 'journal' filtern nach "arXiv" + in 'edit' Notiz ergänzen 'delete (arXiv)'
* in IEEE-Export fehlt mitunter Angabe Verlag -> Spalte 'databaseID' filtern nach "IEEE" + in 'publisher' prüfen, ob Angabe Verlag vorhanden (ggf. manuell "Institute of Electrical and Electronics Engineers (IEEE)" eintragen)
* in Datenbankergebnissen mitunter auch Dokumententypen enthalten, die nicht Gegenstand der Untersuchung sind (book chapter) => rausfiltern: Spalte 'DOI' filtern nach "978" (ggf. cross-check via Spalte 'journal': wirklich Buchkapitel?) + in 'edit' Notiz ergänzen 'delete (book chapter)'
* gewisse Artikeltypen nicht relevant -> Einigung in Vorjahren: "Correction", "Editorial" ausschließen -- "Comment...", "Reply...", "Response..." behalten => Spalte 'title' suchen nach "Correction", "Editorial" + Titel prüfen, ob Suchwörter nicht zufällig vorkommen + in 'edit' Notiz ergänzen 'delete (Correction/Editorial)'
* als XLSX speichern und Datei in OR importieren

# OpenRefine

## DOIs prüfen

* Whitespace von DOIs entfernen

**DOI** -> Edit cells -> Common transforms -> Trim leading and trailing whitespace

* DOI-Registry: Über `https://doi.org/doiRA/{DOI}` lässt sich prüfen, ob eine DOI und wenn ja von welcher DOI-Registry-Agency sie registriert wurde. (Abfrage kann bei ca. 10.000 DOIs eine Weile dauern :coffee: ; vgl. [Dokumentation zentraler DOI-Resolver](https://www.doi.org/doi_handbook/5_Applications.html#5.2))

**DOI** -> Edit column -> Add column based on this column -> Spaltenname: **doiRA**

```python
import urllib2
import json

try:
    url = 'https://doi.org/doiRA/' + value.strip()
    r = urllib2.urlopen(url).read()
    j = json.loads(r)
except:
    return 'ERROR'

status = '||'.join(set([i.get('status', '') for i in j]))
if status:
    return status

ra = '||'.join(set([i.get('RA', '') for i in j]))
if ra:
    return ra
```

* Mögliche Einträge in OpenRefine-Daten nach dieser Abfrage:
  - "ERROR" -> API-Aufruf konnte nicht korrekt verarbeitet werden (ggf. manuell prüfen oder, wenn es viele sind, erneuter API-Aufruf für diese Fälle)
  - "DOI does not exist" -> angefragte DOI nicht registriert (mögliche Gründe: DOI syntaktisch inkorrekt in Ausgangsdaten; Fehler bei Registrierung)
  - "Crossref" (oder "DataCite" etc.) -> Name der DOI-Registrierungsagentur
* Für DOIs mit Status "DOI does not exist": manuell prüfen + ggf. ergänzen/ersetzen
  - entweder direkt ('edit cell') + in 'edit' Notiz 'DOI added manually' bzw. 'DOI corrected manually'
  - oder: diese Fälle exportieren (xlsx) und ggf. Unterstützung suchen (in "edit" Bearbeitungsnotizen erfassen, s.o.); danach Ergebnis als separates OR-Projekt anlegen + über [GREL Funktion cell.cross](https://github.com/OpenRefine/OpenRefine/wiki/GREL-Other-Functions) Daten in Spalten DOI/edit einlesen

## Dubletten

* Hintergrund: Check in Pyhton-Skript beruht auf einfachem Zeichenabgleich für 1) DOIs, 2) Author/Title (vgl. [Manual](https://github.com/tuub/oa-eval/blob/master/manual.pdf)). Einige Datenbanken geben DOI nicht an, obwohl es sie gibt - Abgleich Autor/Titel ist fehleranfällig.
* Es macht vom Zeitaufwand her Sinn, Fälle A + B in dieser Reihenfolge zu behandeln

### Fall A: DOIs korrigiert/ergänzt

* Sofern manuell DOIs korrigiert/ergänzt wurden: Dublettenfunktion in OR nutzen

**DOI** -> Facet -> Customized facets -> Duplicates facet => `true`

* Für positive Fälle im Anschluss bibliografische Angaben prüfen, doppelte Einträge mit den unvollständigeren Angaben markieren ("star" oder "flag") + in 'edit' Notiz anlegen 'delete (duplicate)'

### Fall B: Einträge ohne DOI

* Einige Artikel haben keine DOI oder nur eine Datenbank weist DOI nach und Angaben Author/Title in Datenbanken unterschiedlich. Ggf. Dublettenfunktion in OR nutzen

**title** -> Facet -> Customized facets -> Duplicates facet => Sort by: count

* Für positive Fälle im Anschluss bibliografische Angaben prüfen, doppelte Einträge mit den unvollständigeren Angaben markieren ("star" oder "flag") + in 'edit' Notiz anlegen 'delete (duplicate)'