# T_SESSION
Object that keep session information.

## Basic Example:

\<?php <br>
require "lib/libBJ.php";

$tHTML = T_HTML::getInstance();


$tSession = T_SESSION::getInstance();<br>
$tSession ->validateSession();<br>
$idUser = $tSession ->getNumKey('idUser');<br>
$idUserGroup = $tSession ->getNumKey('idUserGroup');<br>
$title = $tSession ->getKey('title');<br>
<br>
$tHTML->setTitle($title);<br>
$tHTML->setCharset("UTF-8");<br>
<br>
<br>
// all others objects after could be declared and programed here.<br>
<br>
$tHTML->initShow();<br>
$tHTML->showHead();<br>
$tHTML->openBody();<br>
.... <br>
.... <br>
.... <br>
.... <br>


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

