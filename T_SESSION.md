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

### getSession()
Return $_SESSION variable array .<br>
**Example:**<br>
`$session = $tSession->getSession();`<br>

### setKey($key, $value)
set key inside $_SESSION variable.<br>
**Example:**<br>
`$session->setKey('idUser', $idUser);`<br>

### getKey($key)
Return key value inside $_SESSION variable.<br>
Return \'\' if empty.<br>
**Example:**<br>
`$idUser = $session->getKey('idUser');`<br>


### getNumKey($key)
Return key numeric value inside $_SESSION variable.<br>
If is empty or unseted will return 0.<br>
**Example:**<br>
`$idUser = $session->getNumKey('idUser');`<br>


### hasKey($key)
Check if key exists or not.<br>
Return true or false.<br>
**Example:**<br>
`if ($session->hasKey('idUser))`<br>
`{`<br>
`$message = 'Wellcome user ' . $userName  `<br>
`}`<br>

### setName(<nameForm>)
Set form name. The method override constructor name declaration.<br>
**Example:**<br>
`$TForm->setName("billForm");`<br>

