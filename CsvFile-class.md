## Parameters
* Read or Write
* Stream or Path
* Encoding
* with or without Header (column names)
* Array or Dictionary

## Use Cases
### ReadLines
#### To Array
* (hasHeader) -> (array)
* with header, () -> (array, columnNames)

#### To Dictionary
* with header, () -> (dictionary)
* (hasHeader, columnNames) -> (dictionary)

### WriteLines
#### From Array
* (array) -> () without header
* (array, columnNames) -> () with header

#### From Dictionary
* (dictionary, hasHeader) -> ()
* (dictionary, columnNames) -> () with header
