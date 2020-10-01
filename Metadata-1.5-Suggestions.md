# Collect Suggestions for the next Metadata version

* Connection of "unit" in oemetadata and a column with units in a parameter collection
* Connection of "sources" in oemetadata and a rows in a parameter collection


## Literaturhinweise
* Frank Kramer - Ein allgemeiner Ansatz zur Metadatenverwaltung 
* #27 tries to solve the sources
* ISO 8601 does not seem to allow for times specified in UT / UT1. The difference is relevant and has [occured in a metadata file before](https://github.com/OpenEnergyPlatform/data-preprocessing/issues/65).
* Discuss allowing adding arbitrary new keys in string. This might lead to further info. On the other hand it might lead to confusion, difficulties in support with different softwares and to a situation where the available fields like description aren't used to their full potential.
