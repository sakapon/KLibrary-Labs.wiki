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
  * In actual, without header.
* (dictionary, columnNames) -> () with header

## Discussion
Dictionary を使ったとしても、レコードが 0 件の場合は列名がわからない。したがって、列名が必要であれば Dictionary と分けて保持する。
