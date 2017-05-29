Method __construct( )
-----
```
 protected   \rstoetter\cTextParser\cTextParser rstoetter\cTextParser\cTextParser::__construct(string $fname, boolean $debug)
```
* Namespace : rstoetter\cTextParser
* Class name: [cTextParser](rstoetter-cTextParser-cTextParser)
* This method is defined by [rstoetter\cTextParser\cTextParser](rstoetter-cTextParser-cTextParser)

The constructor of cTextParser

Example:


class cParser extends  \rstoetter\cTextParser\cTextParser {
  public function __construct( $fname, $debug = false ) {
     parent::__construct( $fname, $debug );
     $this-&gt;Parse( );
  }
  protected function Parse( ) {

  }
}

$parser = new cParser( &#039;/tmp/tst.txt&#039;, false );



#### Arguments
* $fname **string** - &lt;p&gt;is the path of the text file to parse&lt;/p&gt;
* $debug **boolean** - &lt;p&gt;whether debugging mode should be activated - defaults to false&lt;/p&gt;


#### Returns
    \rstoetter\cTextParser\cTextParser a new instance of cTextParser




