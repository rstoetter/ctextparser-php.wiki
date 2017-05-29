Method ParseIdentifier( )
-----
```
 protected   string rstoetter\cTextParser\cTextParser::ParseIdentifier()
```
* Namespace : rstoetter\cTextParser
* Class name: [cTextParser](rstoetter-cTextParser-cTextParser)
* This method is defined by [rstoetter\cTextParser\cTextParser](rstoetter-cTextParser-cTextParser)

Returns the next identifier in the buffer starting from the internal buffer pointer

An identifier starts with a character of class isidstart() and ends up with characters of class isidstart()





#### Returns
    string the identifier

Example:

$id = $this-&gt;ParseIdentifier( ) ;




