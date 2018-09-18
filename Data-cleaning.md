Data cleaning can be rather time-consuming. But it's worth the effort to get the most out of your data!
Most steps described here can be done manually. But we recommend using [OpenRefine](http://openrefine.org/)!

*to be continued*

# Cleaning to achieve more complete results

## corrupt DOIs

* DOIs could be a) not registered correctly or b) spelled incorrectly in database
* To check DOI status query DOI Registration Agency: `http://doi.org/doiRA/` + `$DOI` -> query returns either Regisration Agency (e.g. Crossref, DataCite) or status information ("DOI does not exist")
* for DOIs with status "DOI does not exist": check (and replace) manually or use [Crossref search API](https://search.crossref.org/)

## duplicates

* Python script uses 2 approaches to remove duplicates: 1) DOIs, 2) author/title. It's a string-based match. 
* Some databases do not include DOI in export files. Python can check duplicates using author/title only which can be error-prone (short names, title includes special characters/formatting etc.)
* Consider looking up titles manually or use [Crossref search API](https://search.crossref.org/) to add more DOIs to your list

# Processing to achieve better evaluation results

## document types

* **Data from InSpec?** InSpec indexes arXiv. If you want to evaluate OA status for *published* articles only you might want to exclude preprints from your list of articles (search/filter for "arXiv" in `column: journals`)
* In some databases you cannot exclude article types such as 'Editorial', 'Correction', 'Reply to' etc. Decide which kind of article types should be excluded (search/filter for respective trigger words in `column: title`)

## journals, publisher

* Names for journals and publishers are included as indexed in the databases (note: for Gold OA journals the publisher name is replaced by the name as indexed in DOAJ).
* Consider to normalizes values if you want to evalutate the number of journals, top journals, the number of publishers, top publishers etc.
* Some publishers have multiple names/imprints: Consider to add a new column (e.g. "publisher group") and match different imprints to group (e.g. Springer Nature -> Nature Publishing Group, Springer, Springer Berlin, Springer-VDI Verlag, ...)

# Cleaning if you plan to share data

* Email addresses might be included in several columns. Consider to anonymize them if you plan to share data within institution or publish data.
* Hint: Open Spreadsheet in e.g. LibreOffe an search/replace: `search: ([a-z0-9._%+-]*@)` and `replace: xxx@`