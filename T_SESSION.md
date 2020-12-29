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

### ::getInstance()
This is a singleton object and can be called by its instance (that was automaticaly created when the lib is executed).<br>
**Example:**<br>
`$tSession = T_SESSION::getInstance();`<br>

### setTimeout($seconds)
Set timeout for session give in seconds.<br>
**Example:**<br>
`$tSession->setTimeOut(3600);`<br>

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

