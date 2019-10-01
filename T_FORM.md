# T_FORM
Object that will implement Form elements into page.

## Basic Example:

\<?php <br>
require "lib/libBJ.php";

$tHTML = T_HTML::getInstance();

$tHTML->setTitle("Form Object Test");<br>
$tHTML->setCharset("UTF-8");



// all others objects after could be declared and programed here.

$tHTML->initShow();<br>
$tHTML->showHead();<br>
$tHTML->openBody();<br>

$tForm = new T_FORM("formHelloWorld", "GET");<br>
$tForm->openForm();<br>

// elements inside form must be inserted or showed here.

$tForm->closeForm();<br>


$tHTML->closeBody();<br>
$tHTML->endShow();<br>
?>