# T_TABLE
Object responsable for mount html table.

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



$tTabMsg = new T_TABLE();<br>
$tTabMsg->setWidth(850);<br>
$tTabMsg->setBorder(0);<br>
$tTabMsg->setCellPadding(0);<br>
$tTabMsg->setCellSpacing(0);<br>
$tTabMsg->cell(0,0)->setWidth(450);<br>
$tTabMsg->set(0,1, "System Login");<br>
$tTabMsg->cell(0,1)->setClass("loginClass");<br>

$tForm = new T_FORM("formLogin", "GET");<br>
$tForm->openForm();<br>
<br>
$tTabMsg->show(); // Doenst matter where you create table. every element showed inside open form period will be inside html element form.<br>
<br>
<br>
$tForm->closeForm();<br>
<br>
<br>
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

### setFormAction("\<url\>")
Set url action of form. It overrides constructor method declaration.<br>
**Example:**<br>
`$TForm->setFormAction("test.php");`<br>

### setFormMethodGet()
Set form method for GET Method. It overrides constructor method declaration.<br>
**Example:**<br>
`$TForm->setFormMethodGet();`<br>

### setFormMethodPost()
Set form method for POST Method. It overrides constructor method declaration.<br>
**Example:**<br>
`$TForm->setFormMethodPost();`<br>


### setID(<id Form>)
Set id name form. The method override constructor name declaration.<br>
**Example:**<br>
`$TForm->setID("billForm");`<br>

### setName(<nameForm>)
Set form name. The method override constructor name declaration.<br>
**Example:**<br>
`$TForm->setName("billForm");`<br>
