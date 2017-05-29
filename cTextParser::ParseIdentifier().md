Method ParseIdentifier( )
-----
```
 protected   string cTextParser::ParseIdentifier()
```
* Namespace : 
* Class name: [cTextParser](-cTextParser)
* This method is defined by [cTextParser](cTextParser)

Returns the next identifier in the buffer starting from the internal buffer pointer

An identifier starts with a character of class isidstart() and ends up with characters of class isidstart()





#### Returns
    string the identifier

Example:

$id = $this-&gt;ParseIdentifier( ) ;




