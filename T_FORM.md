# T_FORM
Object that will implement Form elements into page.

## Basic Example:

\<?php <br>
require "lib/libBJ.php";

$tHTML = T_HTML::getInstance();

$tHTML->setTitle("Form Object Test");<br>
$tHTML->setCharset("UTF-8");



// all others elements after form declaration here.

$tHTML->initShow();<br>
$tHTML->showHead();<br>
$tHTML->openBody();<br>

// Display here other components and/or scripts details.

$tHTML->closeBody();<br>
$tHTML->endShow();<br>
?>