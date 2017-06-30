Method FollowBegrenzer( )
-----
```
 protected   mixed rstoetter\cTextParser\cTextParser::FollowBegrenzer(string $begrenzer)
```
* Namespace : rstoetter\cTextParser
* Class name: [cTextParser](rstoetter-cTextParser-cTextParser)
* This method is defined by [rstoetter\cTextParser\cTextParser](rstoetter-cTextParser-cTextParser)

Discard all characters up to the character $begrenzer

The characters discarded are stored in $m_nextline



#### Arguments
* $begrenzer **string** - &lt;p&gt;the delimiter up to which the script should be scanned&lt;/p&gt;
&lt;p&gt;Example:&lt;/p&gt;
&lt;p&gt;if ( $this-&gt;IsWhitespace( $chr )  ) $this-&gt;FollowBegrenzer( $chr );&lt;/p&gt;





