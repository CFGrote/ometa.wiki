This script adds key-value metadata from a csv file.

## The CSV file
The csv file can be prepared in Excel. The layout is as follows:
### 1. Header row
* The first row contains the keys that will added to images in the dataset.
* The keys should have not have spaces,`-` or`_`.  I recommend using CamelCase.
* The first entry in the header is `FileName` as this first column contains names of the files.

### 2. Body
The rest of file contains the FileName and the values corresponding to the keys. If there is no entry the key will not added to the file.

An example


| FileName | TempAve | ConcDrug1 |   
| -------- | --------|--------|
| IMG1     | 25      |  0     |
| IMG2     | 25      |  1     | 
| IMG3     | 20      |  0     |
| IMG4     | 20      |  1     |




