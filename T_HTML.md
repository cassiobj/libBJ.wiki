# T_HTML Component

Base object that will create all html tag elements, since headers to script and files declarations.

## Basic Example:

\<?php <br>
require "lib/libBJ.php";

$tHTML = T_HTML::getInstance();

$tHTML->setTitle("Hello World");<br>
$tHTML->setCharset("UTF-8");

// all others T_HTML component settings must be set here before start any init and display methods.

$tHTML->initShow();<br>
$tHTML->showHead();<br>
$tHTML->openBody();<br>

// Display here other components and/or scripts details.

$tHTML->closeBody();<br>
$tHTML->endShow();<br>
?>


## Methods

### addViewPort (\<String\>)
Inform T_HTML component which kind viewport will be used in site. It can be used for design responsible sites.<br>
**Example:**<br>
`$tHTML->addViewPort("width=device-width, initial-scale=1");`


