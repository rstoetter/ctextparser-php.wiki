Method FollowsText( )
-----
```
 protected   boolean cTextParser::FollowsText(string $txt, boolean $ignorecase)
```
* Namespace : 
* Class name: [cTextParser](-cTextParser)
* This method is defined by [cTextParser](cTextParser)

Tests, whether the text $txt is found in the text buffer from the actual position on.

The internal pointer will not be moved forward.

Example:


if ( $this-&gt;FollowsText( &#039;/*&#039; ) )$this-&gt;SkipComment( );



#### Arguments
* $txt **string** - &lt;p&gt;is the text to search for&lt;/p&gt;
* $ignorecase **boolean** - &lt;p&gt;is true, if the case of $txt does not matter. Defaults to false.&lt;/p&gt;


#### Returns
    boolean true if the text $txt was found




