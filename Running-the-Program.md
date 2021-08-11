Install Python https://www.python.org/downloads/
On windows you may need to use the custom install option and make sure to tick the option to 'add to environment variables'
These modules are required:
requests 
re
datetime
time
csv
os
json

Download code from https://github.com/bruce-white-mass/conzul-oa-project
Create csv file with header 'DOI' and DOIs listed below
Put csv in Input_data folder
Edit Keys.text in Input_files
Add API key in second line
Add email address to third line (required for Unpaywall)

_Pasted in from the code for reference/further info_
Values are read in from the file keys.txt which is held in the same folder as the program
The first line is a header, the second is a valid key for Sherpa/Romeo, the third is a valid email address used as part of the unpaywall API search
https://v2.sherpa.ac.uk/api/

https://unpaywall.org/products/api

Create three folders within the same folder that the program file is stored – Input_files, Input_data and Output
Verify input file and quit if not found
The input file will be a single column CSV file headed 'DOI' listing all DOIs to be processed.
It is stored in the Input_data folder