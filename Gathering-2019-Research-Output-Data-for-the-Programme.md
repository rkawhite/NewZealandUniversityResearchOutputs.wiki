In order to run the programme we needed to generate a list of DOIs for each New Zealand University. 

This was achieved by searching _Web of Science Core Collection_ and _Scopus_ for research outputs affiliated with each University. Searches were performed for each University individually. A filter was used to limit results to 2019-2020.

The output of this work was a list of DOIs, WOS data csv and Scopus data csv.

The following searches were used.

_**Scopus**_

* AF-ID ( "Victoria University of Wellington" 60002316 ) OR AF-ID ( "Wellington School of Business and Government" 60211364 ) AND ( LIMIT-TO ( PUBYEAR , 2020 ) OR LIMIT-TO ( PUBYEAR , 2019 ) )

* AF-ID ( "University of Waikato" 60004424 ) OR AF-ID ( "The University of Waikato Joint Institute at Zhejiang University City College" 60118069 ) AND ( LIMIT-TO ( PUBYEAR , 2020 ) OR LIMIT-TO ( PUBYEAR , 2019 ) )

* AF-ID ( "Auckland University of Technology" 60023760 ) AND ( LIMIT-TO ( PUBYEAR , 2020 ) OR LIMIT-TO ( PUBYEAR , 2019 ) )

The settings used to export Scopus Data into csv were:
* All Citation Fields
* All Bibliographical Information Fields
* All Funding details Fields apart from Funding Text.

**_Web of Science_**

* ORGANIZATION-ENHANCED:  (University of Auckland) Indexes=SCI-EXPANDED, SSCI, A&HCI, CPCI-S, CPCI-SSH, ESCI, CCR-EXPANDED, IC Timespan=2019-2020

* ORGANIZATION-ENHANCED:  (Auckland University of Technology) Indexes=SCI-EXPANDED, SSCI, A&HCI, CPCI-S, CPCI-SSH, ESCI, CCR-EXPANDED, IC Timespan=2019-2020

* ORGANIZATION-ENHANCED:  (University of Waikato) Indexes=SCI-EXPANDED, SSCI, A&HCI, CPCI-S, CPCI-SSH, ESCI, CCR-EXPANDED, IC Timespan=2019-2020

* ORGANIZATION-ENHANCED:  (Victoria University of Wellington OR Victoria University Wellington) Indexes=SCI-EXPANDED, SSCI, A&HCI, CPCI-S, CPCI-SSH, ESCI, CCR-EXPANDED, IC Timespan=2019-2020

The settings used to export Web of Science Data were:
* Record content = Full Record.
* File Format = Tab Delimited (Win, utf-8)


**Filtering and cleaning the data**
Any record with no DOI was removed from the Web of Science and Scopus csv files. The list of DOIs per university had duplicates removed.
