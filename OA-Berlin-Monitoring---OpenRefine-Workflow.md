Vorgehen Berliner Open-Access-Monitoring:

* Abfrage + Export externe Datenbanken
* Zusammenführung der Daten + API-Abfragen mit Python-Skript (RIS-Dateien vorab prüfen + ggf. RIS-Konfig. anpassen) -> ausführliche Anleitung s. [Manual](https://github.com/tuub/oa-eval/blob/master/manual.pdf) => Export
* **weitere Datenaggregation und -bereinigung mit [OpenRefine](http://openrefine.org) -> ausführliche Beschreibung auf dieser Seite** (s. auch [allgemeine Hinweise zur Datenbereinigung](https://github.com/tuub/oa-eval/wiki/Data-cleaning))

**Empfehlung allgemein**

* Titel, die bei späterer Auswertung nicht berücksichtigt werden sollen, nicht sofort löschen - sondern markieren ("star" oder "flag") - später kann danach gefiltert werden, um etwa nur nicht-markierte Einträge zu exportieren oder markierte Einträge en bloc zu löschen
* Hilfsspalten definieren, um sich bestimmte Schritte "merken" zu können bzw. Bearbeitungsnotizen anzulegen

# Indexspalte anlegen

# DOIs prüfen

* Whitespace von DOIs entfernen, da sonst die in den folgenden Schritten erzeugten URLs nicht funktionieren können:

**DOI** -> Edit cells -> Common transforms -> Trim leading and trailing whitespace

* Über `https://doi.org/doiRA/{DOI}` lässt sich prüfen, ob eine DOI und wenn ja, von welcher DOI-Registry-Agency sie registriert wurde. (vgl. [Dokumentation zentraler DOI-Resolver](https://www.doi.org/doi_handbook/5_Applications.html#5.2))
* Mögliche Einträge in den OpenRefine-Daten nach dieser Abfrage sind:
  - "ERROR" -> API-Aufruf konnte nicht korrekt verarbeitet werden
  - "DOI does not exist" -> angefragte DOI nicht registriert (mögliche Gründe: DOI syntaktisch inkorrekt in Ausgangsdaten; Fehler bei Registrierung)
  - "Crossref" (oder "DataCite" etc.) -> Name der DOI-Registrierungsagentur

**DOI** -> Edit column -> Add column based on this column -> **doiRA**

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
* Für DOIs mit Status "DOI does not exist": manuell prüfen + ggf. ersetzen

# arXiv preprints

* Datenbank InSpec indexiert auch arXiv-Preprints. Diese sollten

**publisher** -> Text filter -> "arxiv" => Einträge markieren ("star" oder "flag")

# Dubletten

* Hintergrund: Check in Pyhton-Skript beruht auf einfachem Zeichenabgleich für 1) DOIs, 2) Author/Title (vgl. [Manual](https://github.com/tuub/oa-eval/blob/master/manual.pdf)). Einige Datenbanken geben DOI nicht an, obwohl es sie gibt - Abgleich Autor/Titel ist fehleranfällig.
* Es macht vom Zeitaufwand her Sinn, Fälle A + B in dieser Reihenfolge zu behandeln...

## Fall A: DOIs korrigiert/ergänzt

* Sofern manuell DOIs korrigiert/ergänzt wurden: Dublettenfunktion in OR nutzen...

**DOI** -> Facet -> Customized facets -> Duplicates facet => `true`

* Für positive Fälle im Anschluss bibliografische Angaben prüfen, doppelte Einträge mit den unvollständigeren Angaben markieren ("star" oder "flag")

**title** -> Facet -> Customized facets -> Duplicates facet => Sort by: count

## Fall B: Einträge ohne DOI

* Einige Titel haben keine DOI, oder nur eine Datenbank weist DOI nach und Angaben Author/Title in Datenbanken unterschiedlich.