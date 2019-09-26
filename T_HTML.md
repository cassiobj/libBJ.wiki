# T_HTML Component

Base object that will create all html tag elements, since headers to script and files declarations.

## Basic Example:

\<\?php<br>
require \"lib\/libBJ.php\";<br>


$tHTML = T_HTML::getInstance()\;<br>

$tHTML->setTitle("Hello World");<br>
$tHTML->setCharset("UTF-8");<br>
// all others T_HTML component settings must be set here before start any init and display methods.

$tHTML->initShow();<br>
$tHTML->showHead();<br>
$tHTML->openBody();<br>

// Display here other components and/or scripts details.


$tHTML->closeBody();<br>
$tHTML->endShow();<br>


?>