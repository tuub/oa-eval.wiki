Data cleaning can be rather time-consuming. But it's worth the effort to get the most out of your data!
Most steps described here can be done manually. We recommend using [OpenRefine](http://openrefine.org/): Querying APIs and parsing data is rather easy; one can find a lot of helpful introductions to OpenRefine online.


# Cleaning to achieve more complete results

## corrupt DOIs

* DOIs could be a) not registered correctly or b) spelled incorrectly in database
* To check DOI status: query DOI Registration Agency: `http://doi.org/doiRA/`+`$DOI` -> query returns either Regisration Agency (e.g. Crossref, DataCite) or status information ("DOI does not exist")
* for DOIs with status "DOI does not exist": check (and replace) manually or use [Crossref search API](https://search.crossref.org/)

## duplicates

* The python script uses two approaches to remove duplicates: 1) DOIs, 2) author/title. It's a string-based match. 
* Some databases do not include DOI in export files. Python can check duplicates using author/title only which can be error-prone (short names, title includes special characters/formatting etc.)
* Consider looking up titles manually or use [Crossref search API](https://search.crossref.org/) to add more DOIs to your list
* after adding/correcting DOIS: search/filter for duplicates in column `DOI` (recommend to use OpenRefine!)


# Enrichment/Processing to achieve better evaluation results

## document types

* Data from InSpec? InSpec indexes arXiv. If you want to evaluate OA status for *published* articles only, you might want to exclude preprints from your list of articles (search/filter for "arXiv" in column `journals`)
* In some databases you cannot exclude article types such as 'Editorial', 'Correction', 'Corrigendum' 'Reply to', 'Response to', 'Erratum', 'Comment', 'Letter to Editor', 'Retracted' etc. Decide which kind of article types should be excluded (search/filter for respective trigger words in column `title` and check carefully whether article should be excluded for formal reasons)

## journals, publisher

* Names for journals and publishers are included as indexed in the databases (note: for Gold OA journals the publisher name is replaced by the name as indexed in DOAJ).
* Consider normalizing values if you want to evalutate the number of journals, top journals, the number of publishers, top publishers etc.
* Filter columns `journal`, `publisher` for empty cells; look-up ISSNs in library catalogue to add journal and/or publisher names (e.g. [ZDB](http://zdb-katalog.de), [EZB](http://ezb.uni-regensburg.de), [WorldCat](http://worldcat.org)).
* Some publishers have multiple names/imprints: Consider to add a new column (e.g. "publisher group") and match different imprints to the respective group (e.g. Springer Nature -> Nature Publishing Group, Springer, Springer Berlin, Springer-VDI Verlag, ...)

## Open Access status

The python scripts queries Unpaywall and extracts data for what Unpaywall considers to be the 'best OA version' (see [Unpaywall Data Format](https://unpaywall.org/data-format)). This may not coincide with your own definition, e.g. free versions on publisher websites are preferred to versions on repositories - even if the articles are not published under an open license. 

### detect green

To detect further OA versions on repositories it is recommended to query Unpaywall and search for `repository` entries in `oa_locations` (recommended to use OpenRefine).

As of September 2018 Unpaywall may flag an OA version from a publisher (seemingly if not distributed via the usual publisher journal domain) as `repository` version (examples detected for Springer, Elsevier, BMJ). You may want to check your identified `repository` items for e.g. ".com" and verify the status manually (beware that some institutions use host services with a .com domain for their institutional repository).

### exclude gratis OA

To detect articles that might not match your own definition of hybrid (e.g. under open license from publisher website):  

1. in column `OA-Status`: filter for "hybrid" 
2. in column `oaDOI[license]`: filter for entries that do not represent Creative Commons license
3. check available license info and if necessary edit status in column `OA-Status`

### Open Access license

To our knowledge Unpaywall reuses license info from Crossref (Crossref element `license`). Some publishers have submitted license information in a field other than `license` when registering article DOIs (e.g. Crossref element `assertion`). To identify further articles that were published under an open license you could query [Crossref](http://api.crossref.org) and filter for relevant license URLs (e.g. search for "creativecommons.org" in JSON response). 
If further openly licensed articles are detected, edit status in column `OA-Status`.

## APC costs

To get a rough estimate of APC costs the APC value from DOAJ is included in the list. To convert the different currencies to Euro use a common exchange rates platform (e.g. [xe.com](https://www.xe.com/)). When evaluating articles published a few years ago, it is advisable to take historical exchange rates into account (e.g. [Current and Historical Rate Tables from xe.com](https://www.xe.com/currencytables/)).

## corresponding authors

### 

The python script can analyze data for several institutions. But: The matching routine for institution names in the script is not optimized to deal with nested content. To avoid 'false positives':

1. in column `found name variant`: search for ";" (all values with multiple entries)
2. verify affiliation for corresponding authors manually
3. if necessary update information in column `found name variant`

### detect further corresponding authors from your institution

The python script might have missed some affiliation information. To identify further articles with corresponding author from your institution(s) try:

1. In column `found name variant`: filter for "None". If the script can't find your institution(s) among the ones listed as affiliations, this might be due to spelling errors or you might find a new name variant/abbreviation for your institution. This is also an easy way to identify articles that have been falsely included in the analysis: Some databases search for affiliations across all indexed fields, e.g. a search for "Freie Universität Berlin" will find all articles published in journals that are hosted by this university.  
2. in column `email`: search for relevant email domains (e.g. "tu-berlin.de")
3. check entry in column `corresponding author` or check article manually
4. update info in column `found name variant` if corresponding author from your institution was verified

A quick note on corresponding authors: Many databases clearly identify the corresponding author, but some do not. In those cases we use the first author as corresponding author. You can find more information on this in the manual or in 
[an analysis we did in 2017](http://doi.org/10.5281/zenodo.999482).

# Cleaning if you plan to share data

Email addresses might be included in several columns (`affiliations`, `corresponding author`, `e-mail`). Consider anonymizing them if you plan to share data within institution or publish data, e.g. in OpenRefine or LibreOffe.

OpenRefine:
```
For respective column: Edit cells
Transform
value.replace(/[a-zA-Z0-9!#$%&'*+\/=?^_`{|}~.-]*@/,"xxx@")
```
Libre Office
``` 
search: ([a-zA-Z0-9!#$%&'*+\/=?^_`{|}~.-]*@)
replace: xxx@
```
