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

## Methods

### _constructor (\<name\>, \<type method\>, \<url\>)
Constructor parameters to declare T_FORM object.<br>
**Example:**<br>
`$TForm = new T_FORM();`<br>
or<br>
`$TForm = new T_FORM("billForm");`<br>
or<br>
`$TForm = new T_FORM("billForm", "POST");`<br>
or <br>
`$TForm = new T_FORM("billForm", "POST", "billInsert.php");`<br>

### getName()
Return form name.<br>
**Example:**<br>
`$nameForm = $TForm->getName();`<br>

### setName(<nameForm>)
Set form name. The method override constructor name declaration.<br>
**Example:**<br>
`$TForm->setName("billForm");`<br>
