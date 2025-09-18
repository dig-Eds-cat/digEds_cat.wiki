# How the data is collected and organised in the _Catalogue_
The _Catalogue of Digital Editions_ is continuously updated with new digital editions and the latest information pertaining to the previously processed entries.
All of the data is collected in a single **c**omma **s**eparated **v**alue (.csv) file. Updates to the .csv file are regularly synced with the _Catalogue of Digital Editions Web App_. 

The .csv file contains a header row with numerous fields, each addressing a particular aspect or feature of digital editions. Each digital edition occupies a row in the .csv file and should provide information for all the fields listed in the header row. **No cell should be left empty**. Having said that, the _Catalogue_ today _does_ contain many empty cells - this is the result of previous developments but efforts are being made to correct the issue. 

This repository contains two .csv files:

1. `digEds_cat.csv`: this is the complete _Catalogue_ and the file you'll want to download, reuse or contribute to.
2. `institutions_places_enriched.csv`: this file collects the coordinates of geographical locations mentioned in the _Catalogue_ for their display in the web application.

# How to contribute a digital edition to the _Catalogue_
See the [CONTRIBUTING.md](https://github.com/dig-Eds-cat/digEds_cat/blob/main/.github/CONTRIBUTING.md) file of this repository.
