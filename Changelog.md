# V1.5

### Major code changes
* Fixes models for computing genetic and temporal effects from Legendre polynomial random regressions.
* Compute and save numerical derivatives of phenotypes across rows and columns
* Compute and save precipitation sum from planting date to aerial imaging event date. Similar to growing degree day (GDD) calculation.

### Requirements for upgrading from V1.4
* Database patch: 00129/AddFamilynameRelatedCvterms.pm
* Database patch: 00130/AddAveragePrecipitationSumCvterms.pm
* Database ontology update: ontology/cxgn_statistics.obo

# V1.4

### Major code changes
* Adds models for computing genetic and temporal effects from Legendre polynomial random regressions.

### Requirements for upgrading from V1.3
* Database patch: 00129/AddAIREMLf90AndSommerModelCvterms.pm
* Database ontology update: ontology/cxgn_statistics.obo