Vorgehen Berliner Open-Access-Monitoring allgemein:

* Abfrage + Export externe Datenbanken
* Zusammenführung der Daten + API-Abfragen mit Python-Skript (RIS-Dateien vorab prüfen + ggf. RIS-Konfig. anpassen) -> ausführliche Anleitung s. [Manual](https://github.com/tuub/oa-eval/blob/master/manual.pdf) => Skript gibt .txt aus (tab-separiert) 
  - **Empfehlung: Unpaywall-Abfrage nicht über das Skript** ([s. Erläuterung](#unpaywall-api-abfragen))
* weitere Datenaggregation und -bereinigung überwiegend mit [OpenRefine](http://openrefine.org) -> ausführliche Beschreibung auf dieser Seite (s. auch [Überblick Datenbereinigung](https://github.com/tuub/oa-eval/wiki/Data-cleaning))

**Hinweise allgemein**

* siehe auch [Datendokumentation von 2017](http://dx.doi.org/10.14279/depositonce-7867): Datei "OABerlin_2017_data-description.pdf"
* Hilfsspalten definieren für Bearbeitungsnotizen (diese z.T. später in Ausgabe in Spalte 'notes' überführen)
* Titel, die bei späterer Auswertung nicht berücksichtigt werden sollen, nicht sofort löschen -- sondern markieren ("star" oder "flag"). Später kann danach gefiltert werden, um etwa nur nicht-markierte Einträge zu exportieren oder markierte Einträge en bloc zu löschen
* bestimmte Schritte kann man sicher cleverer lösen, hier nur Beschreibung zum bisherigen Vorgehen
* Achtung: in OR 3.1 gibt es ein "Problem" bei der Facettierung von Booleschen Werten ([vgl.](https://github.com/OpenRefine/OpenRefine/issues/1662)) -- ggf. Datentyp transformieren in String, damit Werte in Facette gefiltern werden können
* Wie ist vorliegende Dokumentation zu lesen? Allgemeines in Listenform; Anweisungen zur Ausführung einzelner Schritte in GUI von nach Muster:

**DOI** -> Add column by fetching URLs -> **UPW**

* **Wichtig**: `Throttle delay 1000 ms`
* **Wichtig**: `On error: store error`

```
CODE xyz
```

= am Anfang (fett markiert) die jeweilige Spalte, für die eine Aktion ausgeführt werden soll; es folgen Einzelschritte, die über die GUI auszuführen sind (mit Pfeil markiert). wenn neue Spalte anzulegen ist, wird neuer Spaltenname (fett markiert) angegeben. Sind für Ausführung weitere Infos relevant: ebenfalls in Listenform darunter. Darunter folgt Code-Block, der auszuführen ist. In einigen Fälle darunter Beispiele für die zu erwartete Ausgabe (Listenform). (siehe auch [Intro OpenRefine, GREL, Jython](https://github.com/tuub/oagreenservice/blob/master/intro-OR-GREL-jython.md))

# Vorarbeiten Excel

* Daten können theoretisch direkt in OR importiert werden -- ABER: 1. Laden TXT dauert sehr lang (z.T. time-out), mitunter werden Felder nicht korrekt geparsed; 2. mitunter fehlen Angaben zu author (1. Spalte), Zeilen dann wegen row/record modus in OR nicht o.W. sicht/bearbeitbar
* Empfehlung: Vorarbeiten Excel 2016 (z.T. mit PowerQuery) gut lösbar -- Einlesen von XLSX in OR weniger problemanfällig
* Abfrage mit PowerQuery für "allPubs.txt"
  -  Excel öffnen -> Reiter 'Daten' -> 'Neue Abfrage': aus Datei... -> Abfrage bearbeiten: alle Spalten als Typ 'Text', 1. Zeile als Spaltennamen
  - 'index' als 1. Spalte neu anlegen + Index pro Zeile setzen
  - 'edit' als 2. Spalte neu anlegen (zunächst leer)
  - Ergebnis laden, dann weiter ohne Power Query
* Datenbanken SciFinder, InSpec indexieren auch arXiv-Preprints -- reine Preprints jedoch nicht Teil der Untersuchung => rausfiltern: Spalte 'journal' filtern nach "arXiv" + in 'edit' Notiz ergänzen 'delete (arXiv)'
* in IEEE-Export fehlt mitunter Angabe Verlag -> Spalte 'databaseID' filtern nach "IEEE" + in 'publisher' prüfen, ob Angabe Verlag vorhanden (ggf. manuell "Institute of Electrical and Electronics Engineers (IEEE)" eintragen)
* in Datenbankergebnissen mitunter auch Dokumententypen enthalten, die nicht Gegenstand der Untersuchung sind (book chapter) => rausfiltern: Spalte 'DOI' filtern nach "978" (ggf. cross-check via Spalte 'journal': wirklich Buchkapitel?) + in 'edit' Notiz ergänzen 'delete (book chapter)'
* gewisse Artikeltypen nicht relevant -> Einigung in Vorjahren: "Correction" (synonym "Corrigendum"), "Editorial" ausschließen -- "Comment...", "Reply...", "Response..." behalten => Spalte 'title' suchen nach "Correction", "Editorial" + Titel prüfen, ob Suchwörter nicht zufällig vorkommen + in 'edit' Notiz ergänzen 'delete (Correction/Editorial)'
* als XLSX speichern und Datei in OR importieren

# OpenRefine

## DOIs prüfen

* Whitespace von DOIs entfernen:

**DOI** -> Edit cells -> Common transforms -> Trim leading and trailing whitespace

* DOI-Registry: Über Abfrage von `https://doi.org/doiRA/{DOI}` lässt sich prüfen, ob eine DOI und wenn ja von welcher DOI-Registry-Agency sie registriert wurde. (Abfrage kann bei ca. 10.000 DOIs eine Weile dauern :coffee: ; s. auch [Dokumentation zentraler DOI-Resolver](https://www.doi.org/doi_handbook/5_Applications.html#5.2))

**DOI** -> Edit column -> Add column based on this column -> **doiRA**

* **Wichtig**: `Language: Python / Jython`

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
* Für DOIs mit Status "ERROR" + "DOI does not exist": manuell prüfen + ggf. ergänzen/ersetzen
  - entweder direkt ('edit cell') + in Spalten 'edit' + 'notes' Notiz 'DOI added manually.' bzw. 'DOI corrected manually.'
  - oder: diese Fälle exportieren (xlsx) und ggf. Unterstützung suchen (in "edit" Bearbeitungsnotizen erfassen, s.o.); danach Ergebnis als separates OR-Projekt anlegen + über [GREL Funktion cell.cross](https://github.com/OpenRefine/OpenRefine/wiki/GREL-Other-Functions) Daten in Spalten DOI/edit einlesen
  - sofern DOI nicht erfolgreich korrigiert werden kann: in Spalte 'notes' Eintrag "DOI error (not registered)." erfassen

## Dubletten

* Hintergrund: Check in Pyhton-Skript beruht auf einfachem Zeichenabgleich für 1) DOIs, 2) Author/Title (vgl. [Manual](https://github.com/tuub/oa-eval/blob/master/manual.pdf)). Einige Datenbanken geben DOI nicht an, obwohl es sie gibt -- Abgleich Autor/Titel ist fehleranfällig.
* Es macht vom Zeitaufwand her Sinn, Fälle A + B in dieser Reihenfolge zu behandeln

### Fall A: DOIs korrigiert/ergänzt

* Sofern manuell DOIs korrigiert/ergänzt wurden: Dublettenfunktion in OR nutzen

**DOI** -> Facet -> Customized facets -> Duplicates facet => `true`

* Für positive Fälle im Anschluss bibliografische Angaben prüfen, doppelte Einträge mit den unvollständigeren Angaben markieren ("star" oder "flag") + in 'edit' Notiz anlegen 'delete (duplicate)'

### Fall B: Einträge ohne DOI

* Einige Artikel haben keine DOI oder nur eine Datenbank weist DOI nach und Angaben Author/Title in Datenbanken unterschiedlich. Ggf. Dublettenfunktion in OR nutzen

**title** -> Facet -> Customized facets -> Duplicates facet => Sort by: count

* Für positive Fälle im Anschluss bibliografische Angaben prüfen, doppelte Einträge mit den unvollständigeren Angaben markieren ("star" oder "flag") + in 'edit' Notiz anlegen 'delete (duplicate)'


## Unpaywall 

### Unpaywall: API abfragen

* [vgl. API-Doku](https://unpaywall.org/products/api)
* Das Python-Skript extrahiert nur Teile der Daten aus Unpaywall; für vollständige Analyse (Hybrid + Grün OA) brauchen wir alle Angaben. Prinzipiell denkbar, Unpaywall doppelt abzufragen, aber unnötiger Aufwand bei Abfrage + Datenkonsolidierung.
* Abfrage kann bei ca. 10.000 DOIs mehrere Stunden dauern :coffee: -> Empfehlung: erst für kleine Menge testen (in OR 3.0 gab es Probleme mit HTTPS -- dann besser http:// in base URL angeben) und wenn Test erfolgreich Abfrage über Nacht laufen lassen

**DOI** -> Edit column -> Add column by fetching URLs... -> **Unpaywall**

* **Wichtig**: `On Error: store error`
* **Wichtig**: Throttle delay 10 ms
* **Wichtig**: E-Mail-Adresse anpassen

```
if(isNotNull(value),
  'https://api.unpaywall.org/v2/' + value + '?email=INSERT@YOUR.EMAIL',
  null
)
```
### Unpaywall: Daten auslesen

* vgl. [Unpaywall Data Format](https://unpaywall.org/data-format) (Stand Juli 2019: diese Doku nicht ganz auf neuestem Stand, in REST-API gibt es noch weitere Felder, u.a. neues Feld "repository_institution")

**Unpaywall** -> Add column based on this column -> **Unpaywall[is_oa]**

`value.parseJson().is_oa`

**Unpaywall** -> Add column based on this column -> **Unpaywall[journal_is_oa]**

`value.parseJson().journal_is_oa`

**Unpaywall** -> Add column based on this column -> **Unpaywall[bestOA.evidence]**

`value.parseJson().best_oa_location.evidence`

**Unpaywall** -> Add column based on this column -> **Unpaywall[bestOA.host_type]**

`value.parseJson().best_oa_location.host_type`

**Unpaywall** -> Add column based on this column -> **Unpaywall[bestOA.license]**

`value.parseJson().best_oa_location.license`

**Unpaywall** -> Add column based on this column -> **Unpaywall[bestOA]**

```
if(isNotNull(value.parseJson()['best_oa_location']),
    'Evidence: ' + toString(value.parseJson()['best_oa_location'].evidence)
    + ' -- Host Type: ' + toString(value.parseJson()['best_oa_location']['host_type'])
    + ' -- License: ' + toString(value.parseJson()['best_oa_location']['license'])
    + ' -- URL: ' + toString(value.parseJson()['best_oa_location'].url)
    + ' -- Version: ' + toString(value.parseJson()['best_oa_location']['version']),
    null
)
```
* mit dieser Transformation werden verschiedene Felder für die sog. beste OA-Version zusammengefasst
* Bsp. für Output: `Evidence: open (via page says license) -- Host Type: publisher -- License: cc-by -- URL: https://aip.scitation.org/doi/pdf/10.1063/1.5004147 -- Version: publishedVersion`

**Unpaywall** -> Add column based on this column -> **Unpaywall[OA Repos]** 

```
forEach(value.parseJson()['oa_locations'], v,
  if(v['host_type'] == 'repository',
    'Evidence: '           + toString(v['evidence'])
    + ' -- Host-type: '    + toString(v['host_type'])
    + ' -- Landing page: ' + toString(v['url_for_landing_page'])
    + ' -- PDF-Link: '     + toString(v['url_for_pdf'])
    + ' -- License: '      + toString(v['license'])
    + ' -- Version: '      + toString(v['version'])
    + ' -- Repository: '   + toString(v['repository_institution']),
    null
    )
).uniques().join(' || ')
```

* Mit dieser Transformation werden verschiedene Felder zu Repository-Versionen zusammengefasst; Einträge für mehrere Repos durch `||` getrennt. Für Auswertung werden Einträge für mehrere Repositorien später separat aufbereitet (nicht in OR).
* Bsp. für Output: `Evidence: oa repository (via OAI-PMH doi match) -- Host-type: repository -- Landing page: http://depositonce.tu-berlin.de/handle/11303/6153.2 -- PDF-Link: https://depositonce.tu-berlin.de//bitstream/11303/6153.2/17/Documentation.pdf -- License: cc-by-nc-sa -- Version: submittedVersion -- Repository: Technische Universität Berlin - Deposit Once`

* Nacharbeit für Spalte Unpaywall[OA Repos] manuell erforderlich: Suche nach `.com` -> wenn Unpaywall es falsch markiert und a) als Host-Typ `repository` zugewiesen hat, obwohl es sich um Eintrag für Version über Verlag handelt + und es b) nicht noch andere OA-Versionen gibt, die wirklich über Repo verfügbar sind, sollte der Artikel später nicht als "grün" gekennzeichnet werden => in Spalte `notes` erfassen: "Unpaywall flags free version on publisher website as 'repository' version; not counted as green."

* jetzt wollen wir die Fälle identifizieren, für die OA-Version über ein Berliner Repo verfügbar sind
* Dafür zunächst (leere) Hilfsspalte für Berliner Repos anlegen:

**Index** -> Edit column -> Add column based on this column -> Spaltenname: **Berlin Inst. Repositories** / Expression: "x"

**Berlin Inst. Repositories** -> Facet -> Text facet

**Unpaywall[OA Repos]** -> Text filter

Filtern nach "depositonce.tu-berlin.de"

in Facette für **Berlin Inst. Repositories** "x" ersetzen mit Filterausdruck

usw. für alle Repo-URLs, die unter [http://www.open-access-berlin.de/ressourcen/] gelistet sind...
falls ein Artikel über mehrere Berliner Repos verfügbar: Domains mit Trennzeichen " ; " erfassen



## Crossref abfragen

* Wurde in vergangenen Jahren abgefragt, um Angaben zu freier Lizenz zu bekommen (wichtig für OA-Status) bzw. fehlende Einträge zu Verlag/Journal zu ergänzen.
* Abfrage kann bei ca. 10.000 DOIs mehrere Stunden dauern :coffee: -> Empfehlung: erst für kleine Menge testen (in OR 3.0 gab es Probleme mit HTTPS -- dann besser http:// in base URL angeben) und wenn Test erfolgreich Abfrage über Nacht laufen lassen
* für API-Aufruf Mailadresse ergänzen! (dann geht Abfrage schneller, vgl.  [Doku](https://github.com/CrossRef/rest-api-doc#good-manners--more-reliable-service))

**DOI** -> Edit column -> Add column by fetching URLs... -> **CR**

* **Wichtig**: `On Error: store error`
* **Wichtig**: Throttle delay 10 ms
* **Wichtig**: E-Mail-Adresse anpassen

```
'https://api.crossref.org/works/' + value + '?mailto=INSERT@YOUR.EMAIL'
```


## APC: exchange rate

* ungefähre Einschätzung der APC-Kosten auf Basis APC-Angaben aus DOAJ (warum ungefähr? Angaben können veraltet sein; nur Listenpreise = Rabatte etc. nicht berücksichtigt), dort in Originalwährung angegeben -> Konvertierung in Euro in Vergangenheit auf Basis der Wechselkurstabellen von xe.com
* theoretisch könnte dafür auch API-Abfrage gestellt werden -- allerdings i.d.R. zeitaufwändiger als manuelles Erfassen der Umrechnungskurse
* in letzten Jahren immer 2 Werte ermittelt: Umrechnungskurse für a) 1. Januar des Untersuchungsjahres und b) Datum der Auswertung -> 2 neue Spalten für Umrechnungskurse anlegen:

**APC Currency** -> Edit column -> Add column based on this column -> Spaltenname: **xe.com (2018-01-01)** / Expression: "x"

*für aktuelle Umrechnungskurse Datum der Abfrage in Spaltennamen notieren!*

**APC Currency** -> Edit column -> Add column based on this column -> Spaltenname: **xe.com (2019-xx-xx)** / Expression: "x"

* Spalte 'APC Currency' (= Wert DOAJ) + 2 Spalten für Umrechnungskurse (z.B. 'xe.com (2018-01-01)') facettieren -> in 'APC Currency' jeweils Währung auswählen und Wert für Umrechnungskurs erfassen -> historische Kurse s. <https://www.xe.com/currencytables/> (dort Wert aus 'EUR per Unit')

* im Folgenden können die APC-Kosten in EUR umgerechnet werden:

**APC Currency** -> Edit column -> Add column based on this column -> **APC in EUR (2018-01-01)**

`toNumber(cells["APC Amount"].value) * toNumber(cells["xe.com (2018-01-01)"].value)`

* Trennzeichnen Dezimalstelle anpassen (in OR ".", wir wollen ","):

**APC in EUR (2018-01-01)** -> Edit cells -> Transform

`toString(value).replace(".",",")`

*analog verfahren für 2. APC-Spalte, aber Anpassung Spaltennamen erforderlich!*


## Lizenzangaben

* Ziel ist standardisierter Eintrag in Spalte 'licence' (Kurzform, etwa "CC BY"), auf deren Basis später einerseits OA-Status und Daten insgesamt ausgewertet werden können!
* für uns nur relevant: CC-Lizenzen (Bsp. ACS für <https://pubs.acs.org/page/policy/authorchoice_ccby_termsofuse.html> unklar, wie dies juristisch zu bewerten ist. daher zählen wir diese Artikel nicht als CC-Artikel, Lizenzangabe wird nicht übernommen)
* Reihenfolge im Folgenden relevant: erst Angaben DOAJ, dann ggf. Crossref und dann Unpaywall auswerten -> womöglich gibt es Diskrepanz DOAJ/Unpaywall/Crossref -- dann Prio für uns 1) Crossref, 2) Unpaywall, 3) DOAJ (d.h. Angabe in Unpaywall "schlägt" Angabe in DOAJ, aber Crossref "schlägt" Angabe aus Unpaywall). *Ausnahme* Angabe 'pd' in Unpaywall (s. Erläuterung unten)

### a) Hilfsspalten, konsolidieren

* Spalte 'licence' enthält nach Python-Skript vorerst Lizenzangaben aus DOAJ und (sofern erfolgt) erster Unpaywall-Abfrage (via Skript). Quelle konnte man bisher gut unterscheiden: in DOAJ Kurzform in Großbuchstaben (z.B. "CC BY"), in Unpaywall Kurzform in Kleinbuchstaben (z.B. "cc-by"); zudem gibt es in Spalte 'notes' Hinweise (etwa "Identified via DOAJ"). Später ist es hilfreich, die Quelle für Lizenz separat sehen zu können -> neue (leere) Spalte anlegen:

**Index** -> Edit column -> Add column based on this column -> Spaltenname: **license source** / Expression: "x"

* Erfassen DOAJ als Quelle der Lizenz:

**license source** -> Facet -> Text facet

**notes** -> Text filter -> "DOAJ"

für Facette **license source** Eintrag "x" ersetzen mit "DOAJ"

### b) Crossref-Feld 'license'

* Crossref-Daten auslesen für Feld 'license': Hilfsspalte angelegen; *alle* vorhandenen Werte von Crossref übernehmen und ergänzen um Angabe, auf welche Art von Inhalt ([vgl. Vokabular in Crossref-Doku](https://github.com/CrossRef/rest-api-doc/blob/master/api_format.md#license)) sich die Lizenzangabe bezieht (mehrere Einträge durch `||` getrennt)

**CR** -> Edit column -> Add column based on this column -> **CR-lic**

```
forEach(value.parseJson().message.license,v,
'content-version: ' + v['content-version'] + ' -- ' + v.URL
).join(' || ')
```

* Beispiel 1 für Ausgabe: `content-version: vor -- http://pubs.acs.org/page/policy/authorchoice_termsofuse.html`
* Beispiel 2 für Ausgabe: `content-version: tdm -- https://www.elsevier.com/tdm/userlicense/1.0/ || content-version: vor -- http://creativecommons.org/licenses/by-nc-nd/4.0/`

* es kann nun jede Menge Noise geben -- wir interessieren uns nur für CC-Lizenzen für die Verlagsversion (`content-version: vor`). (Leider geben nicht alle Verlage es schemakonform an - wenn `content-version: unspecified` kann man zunächst davon ausgehen, dass sich Angabe auch auf Verlagsversion bezieht.)
* also erst neue leere Spalte 'Crossref license' anlegen
* dann **CR-lic** filtern nach CC-Lizenzen -> check, dass Lizenz für Verlagsversion gilt -> Lizenz-URL in Spalte 'Crossref license' übernehmen + überflüssige Angaben bereinigen (final sollte hier nur z.B. "http://creativecommons.org/licenses/by/4.0/" stehen

* Crossref als Quelle der Lizenz erfassen:

**Crossref license** -> Facet -> Customized facet -> Facet by null => `false`

**license source** -> Text facet

**license source** vorhandenen Eintrag (z.B. "x", ggf. auch "DOAJ") ersetzen mit "Crossref"

* Eintrag in Spalte 'licence' übertragen:

**licence** -> Text facet

Einträge in 'Crossref license' nach und nach in Facette auswählen -> für Facette **licence** Eintrag anpassen (Kurzform! also z.B. "CC BY")


### c) Crossref-Feld 'assertion'

* Crossref-Daten auslesen für Feld 'assertion'

**CR** -> Edit column -> Add column based on this column -> **CR-ass**

`forEach(value.parseJson().message.assertion,v,v.URL).join('||')`

* womöglich gibt es keine Fälle mehr, in denen Verlage Lizenzangabe in falsches Feld packen? Dann kann die Spalte 'CR-ass' auch wieder gelöscht werden. Falls es hier doch noch Lizenzangaben gibt: Wert übernehmen in Spalte 'Crossref license', Kurzform in 'licence' und Lizenzquelle in 'license source' eintragen (s.o.)

* sofern CC-Lizenz in Crossref gefunden wurde: in Spalte 'notes' Eintrag "Identified via Crossref." ergänzen

### d) Unpaywall-Daten auslesen

* In Unpaywall wird Lizenz "nur" in Kurzform ausgegeben (z.B. "CC BY" statt Lizenz-URL). Mitunter findet man in Unpaywall Angabe "implied-oa" (vgl. [Unpaywall-Doku](http://unpaywall.org/data-format)) oder Angabe Lizenz fehlt -- und findet in Crossref dann doch CC-Lizenz. Das lag in Vergangenheit häufig daran, dass Verlage die Lizenzangabe in Crossref-Feld ausgeben, das dafür nicht vorgesehen ist (insbes. RSC -- in Feld 'assertion' statt in 'license', s. auch [Crossref-Doku](https://github.com/CrossRef/rest-api-doc)) oder Unpaywall konnte aus anderen Gründen Lizenzinfo nicht verarbeiten.
* Achtung bei Angabe 'pd': in Vergangenheit mehrfach Fälle, in denen Unpaywall fälschlich einen Artikel als "public domain" markiert hat. Wenn wir sonst keine Lizenzangaben (Crossref) haben, sind diese Fälle ggf. manuell zu prüfen, wenn Daten sehr sauber sein sollen
* Daten auslesen:

**Unpaywall** -> Edit column -> Add column based on this column -> **Unpaywall[bestOA.license]**

`value.parseJson().best_oa_location.license`

* Konsolidieren Lizenzinfo + erfassen Unpaywall als Quelle der Lizenz:

**licence** -> Text facet

**license source** -> Text facet

**Unpaywall[bestOA.license]** -> Text facet

**Unpaywall[bestOA.host_type]** -> Text facet -> filtern nach "publisher"

Einträge in 'Unpaywall[bestOA.license]' nach und nach in Facette auswählen -> für Facette **licence** ggf. Eintrag anpassen + für Facette **license source** vorhandenen Eintrag (z.B. "x", ggf. auch "DOAJ") ersetzen mit "Unpaywall"


## Normalisierung

* Namensformen für Zeitschriften + Verlag sind so aufgeführt wie in Datenbanken indexiert (mitunter Feld auch mal leer) -- Ausnahme: für Gold OA Journale wird Verlagsname ersetzt mit Angabe aus DOAJ
* in Vergangenheit wurden Zeitschriftentitel vereinheitlicht - aber in letzten 2 Jahren nicht ausgewertet, ggf. also verzichtbar (Vorgehen analog zu Spalte **publisher**)

### Verlage

#### Artikel ohne Verlagsangabe

* Spalte **publisher** filtern, um Artikel mit fehlenden Angaben zu identifizieren -> ISSN look-up, um Verlagsnamen zu ergänzen (z.B. [ZDB](http://zdb-katalog.de), [EZB](http://ezb.uni-regensburg.de), [WorldCat](http://worldcat.org))
publisher (normalize, check for null) + publisher group 

**publisher** -> Facet -> Customized facets -> Facet by blank => `true`

Spalten **publisher**, **ISSN** + **journal** -> Facet -> Text facet

* ermittelten Verlagsnamen in Spalte **publisher** eintragen (über *edit cell* oder en bloc pro Zeitschrift)
* in Vergangenheit konnte für einige wenige Artikel Verlag nicht ermittelt werden und musste frei bleiben (Pub.jahr 2017 final: 17 Fälle)

#### Verlagsnamen normalisieren

* in Cloud liegt xlsx, auf deren Basis Normalisierung abgekürzt wurde, in dem normalisierte Werte von Vorjahresauswertung "gemappt" werden -> Unterordner "_EDIT-output-files": OABerlin2016_data_xlsx_publishedData2016-cross-with-original-input-data_normalizeJOURNAL-PUBLISHER.xlsx
* als separates OR-Projekt anlegen + über [GREL Funktion cell.cross](https://github.com/OpenRefine/OpenRefine/wiki/GREL-Other-Functions) Daten in neue Spalte **publisher_reconciled** einlesen
* Rest ist Fleißarbeit: Facette für Spalte **publisher_reconciled** anlegen, Einträge prüfen und manuell Schreibformen angleichen
* (Spalte **publisher** mit Originalwert kann ganz am Ende gelöscht werden, bis Fertigstellung sicherheitshalber als Hilfsspalte behalten)

#### Verlagsgruppe (publisher group)

* einige Verlagsgruppen haben verschiedene Imprints. Um Auswertung auf Ebene der Verlagsgruppe zu ermöglichen, ist neue Spalte **publisher group** anzulegen: Standardmäßig wird dabei zunächst einfach der Wert der Ausgangsspalte übernommen und dann manuell in neuer Spalte Verlagsgruppe für bestimmte Verlage/Imprints ergänzt

**publisher_reconciled** -> Edit column -> Add column based on this column... -> **publisher group**

**publisher_reconciled** -> Text facet

**publisher group** -> Text facet

für folgende Formen den Wert in **publisher group** ersetzen mit Verlagsgruppe (ggf. vorab nach weiteren Imprints in Verlagsnamen suchen, die in Vorjahren nicht enthalten waren):

  - *Wiley*: American Geophysical Union (AGU); International Union of Crystallography (IUCr); John Wiley and Sons; Wiley; Wiley-Blackwell; Wiley-VCH)
  - *Springer Nature*: Nature Publishing Group; Springer; Springer Healthcare; Springer Heidelberg; Springer International Publishing; Springer Medizin; Springer Nature; Springer New York; Springer Singapore; Springer-VDI-Verlag
  - *Wolters Kluwer*: Medknow Publications; Ovid Technologies (Wolters Kluwer Health); Wolters Kluwer
  - *IOP Publishing*: IOP Publishing; American Astronomical Society; Japan Society of Applied Physics

### OA status

* Status "gold" bereits markiert von Python-Skript (ggf. cross-check mit Spalte 'notes' -> "Identified via DOAJ."
* Sofern Unpaywall nicht mit Python abgefragt wurde: alle Angaben durch Filtern/Facettieren in Spalte 'OA status' nachtragen (sonst "nur" neu identifizierte Werte) nachtragen -- in dieser Reihenfolge (!)

a) **OA status = hybrid**

`Unpaywall[is_oa] = TRUE` + `Unpaywall[host_type] = publisher` + `license = CC*`

(Status "gold" nicht überschreiben, ggf. cross-check mit `OA status != gold` + `license = CC*`)

b) **OA status = green** -> *dafür relevant, dass vorab Einträge in Spalte 'Unpaywall[OA Repos]' bereinigt wurden (".com")*

`OA status != gold OR hybrid` + `Unpaywall[is_oa] = TRUE` + `Unpaywall[OA Repos] != BLANK`

* **Notiz ergänzen**: für Artikel mit Status "hybrid" bzw. "green" -> in Spalte 'notes' Eintrag "Identified via Unpaywall." ergänzen
* alle anderen einheitlich markieren - in Vorjahren Angabe "None", für Auswertung sinnvoll wäre auch "closed"

c) Plausibilitätscheck: alle CC-Artikel korrekt als OA-Artikel erkannt?

Einträge für `license = CC*` + `OA status = closed` ? 

* tritt dann auf, wenn in Crossref CC-Lizenz erfasst, aber Unpaywall Artikel nicht als OA / CC-Lizenz erkannt hat
* Empfehlung: Artikel einzeln prüfen (sehr wahrscheinlich nur wenige Fälle)
* **Eintrag manuell ändern**: 'OA status' = "hybrid" -> in Spalte 'notes' ggf. Eintrag "Identified via Crossref." ergänzen (sofern noch nicht vorhanden)

## Institution corresponding author

* Skript analysiert Affiliationsangaben für corresponding author auf Basis der Namensformen, die pro Inst. in Skript angesetzt werden -- bzw. Inst. wurde manuell ermittelt ('docstobechecked.txt') -> in Spalte **found name variant** wird Kurzform der jeweiligen Inst. ausgegeben (z.B. "FU") - bzw. "None"

### Mehrfachaffiliation

* automatische Detektion Institution bei Mehrfachaffiliation sehr fehleranfällig: Spalte **found name variant** facettieren, Einträge mit mehreren Berliner Inst. auswählen -> Mehrfachangaben manuell verifizieren (Artikel aufrufen) + ggf. Eintrag in **found name variant** korrigieren (watch out for false friends, eg "campus berlin buch" = leibniz inst. statt Charité)

### Institution corr. author ergänzen

* mitunter wurde vom Skript nicht automatisiert erkannt, dass Artikel corr. author von einer Berlin Inst. hat -> cross-check:

Spalte **found name variant** facettieren + "None" bzw. leere auswählen

**e-mail** -> Text filter 

*jeweils für domain names*: ash-berlin.eu ; charite.de; beuth-hochschule.de ; fu-berlin.de ; hu-berlin.de ; htw-berlin.de ; hwr-berlin.de ; tu-berlin.de ; udk-berlin.de

* Affiliation corr. author nach Vorlage Artikel verifizieren + ggf. in Spalte **found name variant** jeweilige Kurzform der Inst. nachtragen

# Nacharbeiten für Auswertung/Datenveröffentlichung

* Whitespace für alle Spalten entfernen:

**SPALTE** -> Edit cells -> Common transforms -> Trim leading and trailing whitespace

* Spalten bereinigen/umbenennen zwecks besserer Verständlichkeit (**SPALTE** -> Edit column -> Rename this column)
  * Spalte umbenennen: **found name variant** -> **institution of corr. author**
  * Spalte umbenennen: **OA-Status** -> **OA status**
  * Spalte umbenennen: **databaseID** -> **database name**
  * Spalte löschen: **all identified name variants**

* Anonymisierung Mailadressen (Ziel: Schreibweise der Adressen z.B. "xxx@tu-berlin.de"): für Spalten **e-mail** + **institution of corr. author** (anfangs Spaltenname **found name variant**) + **corresponding author** + **affiliations** mit regex

**e-mail** -> Edit Cells -> Transform... 

```
value.replace(/[a-zA-Z0-9!#$%&'*+\/=?^_`{|}~.-]*@/,"xxx@")
```

* Hilfsspalte **edit** / **notes** konsolidieren:
  * vgl. Angaben in [Datendokumentation 2017, S. 6/7](https://depositonce.tu-berlin.de/bitstream/11303/8738/9/OABerlin_2017_data-description.pdf): wünschenswert, dass Bearbeitungschritte/Quellen für bestimmte Angaben analog nachvollziehbar sind...

* Sortierung Spalten anpassen (analog zu Vorjahr)

# Nacharbeiten Excel: Repo-Datei

**Was ist zu tun?** Auf Basis der finalen Datei „OABerlin2018_data.xlsx“ und mithilfe von PowerQuery zusätzliche Excel-Datei mit gesondert aufbereiteten Repo-Daten (Spalte "Unpaywall[OA Repos]") erstellen

**Warum?** Unpaywall findet mitunter verschiedene OA-Versionen eines Artikels auf verschiedenen Repositorien. Besondere Aufbereitung der Daten ermöglicht granulare Auswertung für grünen OA-Anteil -> Fragen z.B.: Wie häufig wurde ein Artikel auf Repositorium abgelegt? Welche Repositorien werden besonders häufig benutzt?

**Was wird gebraucht?** Anleitung erstellt für Microsoft Excel 2016 (auf Windows 10)


Anleitung erstellt für Microsoft Excel 2016 (auf Windows 10)

1. Excel öffnen -> Reiter „Daten“ -> „Neue Abfrage“ -> „Aus Datei“ -> „Aus Arbeitsmappe“ -> Datei + gewünschtes Tabellenblatt auswählen -> „Bearbeiten“
2. Alle weiteren Schritte laufen im Power Query Editor!
3. Nicht benötigte Spalten löschen -> übrig bleiben sollen auf jeden Fall: `index, authors, title, OA status, DOI, publisher, publisher group, institution of corr. author, notes, Unpaywall[OA Repos], Berlin Inst. Repositories`

4. Spalte ‚Unpaywall[OA Repos]‘ duplizieren (Originalwert bleibt somit erhalten, nur sicherheitshalber)
5. Spalte ‚Unpaywall[OA Repos] - Kopie‘ filtern nach Zellen mit Inhalt: für Wert „(NULL)“ bzw. „(leer“) deaktivieren (Hintergrund: uns interessieren an der Stelle nur Einträge, für die es auch Repo-Version gibt) 
6.	Spalte ‚Unpaywall[OA Repos] - Kopie‘ teilen: Spalte nach Trennzeichen teilen
  * Benutzerdefiniert: Trennzeichen „ || “ (mit Leerzeichen)
  * Aufteilen: bei jedem Vorkommen des Zeichens
  * Erweiterte Optionen: Aufteilen in Spalten

7. Alle Spalten ‚index‘ bis ‚Berlin Inst. Repositories‘ auswählen -> Rechtsklick -> Andere Spalten entpivotieren
8. Spalte ‚Attribut‘ umbenennen in ‚OA Repos_entry-no‘
9. Spalte ‚ OA Repos_entry-no‘ -> Wert ersetzen: „ - Kopie“ ersetzen mit nichts (in Zelle sollte dann „Unpaywall[OA Repos].1“ usw. stehen (Hintergrund: Wert in Spalte ‚index‘ kennzeichnet Artikel, Wert in dieser Spalte kennzeichnet die Repo-Version pro Artikel – denn mitunter gibt es mehrere Repo-Versionen pro Artikel)
10. Spalte ‚Wert‘ teilen: Spalte nach Trennzeichen teilen
  * Benutzerdefiniert: Trennzeichen „ -- “ (mit Leerzeichen)
  * Aufteilen: bei jedem Vorkommen des Zeichens
  * Erweiterte Optionen: Aufteilen in Spalten

11. Spalten umbenennen
  * Wert.1 -> OA Repos_Evidence
  * Wert.2 -> OA Repos_Host-type
  * Wert.3 -> OA Repos_Landing-page
  * Wert.4 -> OA Repos_PDF-Link
  * Wert.5 -> OA Repos_License
  * Wert.6 -> OA Repos_Version
  * Wert.7 -> OA Repos_Repository

12. Für die umbenannten Spalten: redundanten Wert ersetzen mit nichts -> zum Beispiel für Spalte ‚OA Repos_Host-type‘: Wert „Host-type: “ ersetzen mit nichts (in Zelle sollte dann „repository“ usw. stehen
13. Jeweils Spalten ‚OA Repos_Landing-page‘ + ‚OA Repos_PDF-Link‘ duplizieren
14. Jeweils neue Spalte ‚OA Repos_Landing-page - Kopie‘ bzw. ‚ OA Repos_PDF-Link - Kopie‘ : Spalte nach Trennzeichen teilen
  * Benutzerdefiniert: Trennzeichen „/“ (ohne Leerzeichen)
  * Aufteilen: bei jedem Vorkommen des Zeichens
  * Erweiterte Optionen: Aufteilen in Spalten
  * Spaltenzahl für Teilung: 3
15. Spalte ‚OA Repos_Landing-page - Kopie.3‘ umbenennen in ‚OA Repos_Landing-page_Domain‘
16. Spalte ‚OA Repos_PDF-Link - Kopie.3‘ umbenennen in ‚OA Repos_PDF-Link_Domain‘
17. Spalten ‚…- Kopie.1‘ + ‚… - Kopie.2‘ löschen
18. In Reiter „Spalte hinzufügen“ -> „Benutzerdefinierte Spalte“
  * Neuer Spaltenname: OA-Repos_Domain
  * Benutzerdefinierte Spaltenformel: `each if [#"OA Repos_Landing-page_Domain"] is null then [#"OA Repos_PDF-Link_Domain"] else [#"OA Repos_Landing-page_Domain"]`

19.	Reiter „Start“ -> „Schließen & laden“



