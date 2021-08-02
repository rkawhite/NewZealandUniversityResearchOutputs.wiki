# Analysis of funder information
## General Notes
* Funder data comes from Scopus (also the file has a Crossref column but Scopus is more comprehensive). Could use both but haven't so far.
* It is stored in (2019 output file), in 2018 it was col AV
* This data is quite messy. A single funders may be named in a variety of ways

## How to search for funder strings - formulae
Rutherford -- ISNUMBER(SEARCH("Rutherford Discovery Fellowship",AV2))

Marsden (but not the UK Royal Marsden) -- AND(ISNUMBER(SEARCH("Marsden",AV2)),NOT(ISNUMBER(SEARCH("Royal Marsden",AV2))))

MBIE -- =OR(ISNUMBER(SEARCH("Royal Society of New Zealand",AV2)),ISNUMBER(SEARCH("Royal Society of NZ",AV2)),ISNUMBER(SEARCH("New Zealand Royal Society",AV2)),ISNUMBER(SEARCH("RSNZ",AV2)),ISNUMBER(SEARCH("Royal Society Te Aparangi",AV2)),BA2=TRUE)

HRC -- OR(ISNUMBER(SEARCH("Health Research Council of New Zealand",AV2)),ISNUMBER(SEARCH("Health Research Council of NZ",AV2)),ISNUMBER(SEARCH("Health Research Council New Zealand",AV2)),ISNUMBER(SEARCH("Health Research Council (HRC) of New Zealand",AV2)),ISNUMBER(SEARCH("New Zealand Health Research Council",AV2)),ISNUMBER(SEARCH("NZ Health Research Council",AV2)),ISNUMBER(SEARCH("Health Research Council NZ",AV2)),ISNUMBER(SEARCH("Health Research Council (NZ)",AV2)),ISNUMBER(SEARCH("Health Research Council (HRC) New Zealand",AV2)))

## How to compare national funders
NZ govt (formula checks for TRUE in any of the cells checking for names of NZ funders) -- =OR(BA2,BB2,BC2,BD2)

US govt (the last part of the formula is to exclude a number of non-US funders that use "of" in their name, the US does not) -- =AND(OR(ISNUMBER(SEARCH("National Institute for Health Research",AV2)),ISNUMBER(SEARCH("National Institutes of Health",AV2)),ISNUMBER(SEARCH("National Science Foundation",AV2))),NOT(ISNUMBER(SEARCH("National Science Foundation of",AV2))))

UK Govt -- =OR(ISNUMBER(SEARCH("Biotechnology and Biological Sciences Research Council",AV2)),ISNUMBER(SEARCH("Economic and Social Research Council",AV2)),ISNUMBER(SEARCH("Engineering and Physical Sciences Research Council",AV2)),ISNUMBER(SEARCH("National Institute for Health Research",AV2)))

AU Govt -- OR(ISNUMBER(SEARCH("Australian Research Council",AV2)),ISNUMBER(SEARCH("National Health and Medical Research Council",AV2)))


## Links to funder info in our published paper for example of our analysis of 2017 outputs by NZ researchers
[Proportion of open articles funded by major New Zealand funders](https://doi.org/10.7717/peerj.11417/table-10)

[Comparison of funded articles by country](https://doi.org/10.7717/peerj.11417/table-11)