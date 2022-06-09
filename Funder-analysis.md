## General Notes
* Funder data comes from Scopus (also the file has a Crossref column but Scopus is more comprehensive). Could use both but haven't so far.
* It is stored in (2019 output file), in 2018 it was col AV
* This data is quite messy. A single funder may be named in a variety of ways.
* For the 2020 data a new columns were created with the heading for each NZ funder eg: MBIE.
* **Please note that these formulas may need to be updated to match the funder column in the csv file**

## How to search for funder strings - formulae
Funder|Notes|formula
-----------|---------------------------|---------------------
Rutherford |usually consistent spelling|=ISNUMBER(SEARCH("Rutherford Discovery Fellowship",AV2))
Marsden |(but not the UK Royal Marsden)|=AND(ISNUMBER(SEARCH("Marsden",AV2)),NOT(ISNUMBER(SEARCH("Royal Marsden",AV2))))
Royal Society|but not other country's similar orgs|=OR(ISNUMBER(SEARCH("Royal Society of New Zealand",AV2)),ISNUMBER(SEARCH("Royal Society of NZ",AV2)),ISNUMBER(SEARCH("New Zealand Royal Society",AV2)),ISNUMBER(SEARCH("RSNZ",AV2)),ISNUMBER(SEARCH("Royal Society Te Aparangi",AV2)),BA2=TRUE)
MBIE|accounts for different variations, including comma after "Business" or not|=OR(ISNUMBER(SEARCH("Ministry of Business",AV2)),ISNUMBER(SEARCH("Ministry for Business",AV2)),ISNUMBER(SEARCH("MBIE",AV2)))
HRC|lots of variations to account for here|=OR(ISNUMBER(SEARCH("Health Research Council of New Zealand",AV2)),ISNUMBER(SEARCH("Health Research Council of NZ",AV2)),ISNUMBER(SEARCH("Health Research Council New Zealand",AV2)),ISNUMBER(SEARCH("Health Research Council (HRC) of New Zealand",AV2)),ISNUMBER(SEARCH("New Zealand Health Research Council",AV2)),ISNUMBER(SEARCH("NZ Health Research Council",AV2)),ISNUMBER(SEARCH("Health Research Council NZ",AV2)),ISNUMBER(SEARCH("Health Research Council (NZ)",AV2)),ISNUMBER(SEARCH("Health Research Council (HRC) New Zealand",AV2)))

## How to compare national funders
Country|Notes|Formula
-----------|---------------------------|---------------------
NZ govt|formula checks for TRUE in any of the cells checking for names of NZ funders|=OR(BA2,BB2,BC2,BD2)
US govt|the last part of the formula is to exclude a number of non-US funders that use "of" in their name, the US does not|=AND(OR(ISNUMBER(SEARCH("National Institute for Health Research",AV2)),ISNUMBER(SEARCH("National Institutes of Health",AV2)),ISNUMBER(SEARCH("National Science Foundation",AV2))),NOT(ISNUMBER(SEARCH("National Science Foundation of",AV2))))
UK Govt|fairly standard in the names of their major funders in the UK|=OR(ISNUMBER(SEARCH("Biotechnology and Biological Sciences Research Council",AV2)),ISNUMBER(SEARCH("Economic and Social Research Council",AV2)),ISNUMBER(SEARCH("Engineering and Physical Sciences Research Council",AV2)),ISNUMBER(SEARCH("National Institute for Health Research",AV2)))
AU Govt|Two major AU funders|=OR(ISNUMBER(SEARCH("Australian Research Council",AV2)),ISNUMBER(SEARCH("National Health and Medical Research Council",AV2)))

## How to analyse research listed as funded by your university
This is to be viewed with some caution, since authors may well list their university as a funder during an article submission process even if they're not really specifically funded. However the above formulae can be used as a basis for finding the right string in the funder column.

## Filters for analysis in pivot tables
### NZ v other countries
* Year
* NZ reprint author
* author count>20
* NZ Govt
* US govt
* UK govt
* AU govt
* and "Is OA" for count and percentage

### NZ funders
* Year
* NZ reprint author
* author count>20
* Rutherford
* Marsden
* Royal society of NZ
* MBIE
* HRC
* and then "OA status" to break down each funder in to the different access types; do both count and percentage

## Links to funder info in our published paper for example of our analysis of 2017 outputs by NZ researchers
[Proportion of open articles funded by major New Zealand funders](https://doi.org/10.7717/peerj.11417/table-10)

[Comparison of funded articles by country](https://doi.org/10.7717/peerj.11417/table-11)

