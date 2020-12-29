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
$tTabMsg->setClass("loginTable");<br>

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

### _constructor (\<isBootStrap\>)
Constructor parameters to declare T_TABLE object.<br>
Parameters:<br>
isBootStrap - Boolean parameter that indicates if bootstrap mode is activated or not.Default value is false<br>
**Example:**<br>
`$table = new T_TABLE();`<br>
or<br>
`$table = new T_TABLE(true);`<br>

### getName()
Return html table name or id.<br>
**Example:**<br>
`$tableName = $table->getName();`<br>

### setBootstrap(\<isBootStrap\>)
Set bootstrap parameter on for object T_TABLE.<br>
Parameter:<br>
isBootStrap - Boolean value. True is bootstrap parameter on. <br>
**Example:**<br>
`$table->setBootstrap(true);`<br>

### setName(\<name\>)
Set html table name and id.<br>
Parameter:<br>
name - String value.<br>
**Example:**<br>
`$table->setName("tbList");`<br>

### setStrip(\<isStripped\>)
Set table as strip table for bootstrap mode.<br>
Parameter:<br>
isStripped - Boolean value. True is parameter on. <br>
**Example:**<br>
`$table->setBootstrap(true);`<br>

### setHover(\<isHover\>)
Set table as hover table for bootstrap mode.<br>
Parameter:<br>
isStripped - Boolean value. True is on. <br>
**Example:**<br>
`$table->setHover(true);`<br>
 
