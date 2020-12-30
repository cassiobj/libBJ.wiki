# T_COMBO
Object for select component html.

## Basic Example:
 
$comboTecno = new T_COMBO (); <br>
$comboTecno->addElement ( "0", "Select Technology" ); <br>
$comboTecno->addElement ( "3G", "3G" ); <br>
$comboTecno->addElement ( "4G", "4G" ); <br>
$comboTecno->addElement ( "5G", "5G" ); <br>
$comboTecno->setValue ( "0" ); <br>
$comboTecno->show(); <br>

## Methods

### _construct ()
Constructor T_COMBO.<br>
Parameter:<br>
none<br>
**Example:**<br>
`$comboTecno=new T_COMBO(); `<br>


### getBackgroundColor()
Get background color of select component.<br>
Return Type:<br>
String with hex value color or html macro color codes.<br>
**Example:**<br>
`$color=$comboTecno->getBackgroundColor();`<br>

### getClass()
Return select component class(css).<br>
Return Type:<br>
String with class name.<br>
**Example:**<br>
`$comboTecno->setClass($comboType->getClass());`<br>

### getColor()
Return select component color.<br>
Return Type: String<br>
String with hex value color or html macro color codes. <br>
**Example:**<br>
`$color = $comboTecno->getColor();`<br>

### getDisabled()
Return if select component is set as disabled or not.<br>
Return Type: Boolean<br>
true for disable, false for enable<br>
**Example:**<br>
`$disabled= $comboTecno->getDisabled();`<br>


### getHeight()
Return select component height style parameter.<br>
Return Type: String<br>
String with height value (the same value that you set)<br>
**Example:**<br>
`$height= $comboTecno->getHeight();`<br>


### getID()
Return html select component ID.<br>
Return Type: String<br>
String with id.<br>
**Example:**<br>
`$nameID = $comboTecno->getID();`<br>

### getName()
Return name and id select component.<br>
Return Type: String<br>
String with name.<br>
**Example:**<br>
`$name = $comboTecno->getName();`<br>

### getTextAlign()
Return html select component text-align style parameter.<br>
Return Type: String <br>
String with HTML text-aling Keyword css value
**Example:**<br>
`$alignment = $comboTecno->getTextAlign();`<br>


### getWidth()
Return select component style width parameter.<br>
Return Type: String <br>
String with widthvalue (the same value that you set)<br>
**Example:**<br>
`$width= $comboTecno->getWidth();`<br>

### setBackgroundColor(\<color\>)
Set background color of html select component.<br>
Parameter:<br>
Color - string with hex value color or html macro color codes.<br>
**Example:**<br>
`$comboTecno->setBackgroundColor("BLUE");`<br>

### setClass(\<class\>)
Set select component class(css).<br>
Parameter:<br>
class - String with css class name. <br>
**Example:**<br>
`$comboTecno->setClass('blueSelect');`<br>

### setColor(\<color\>)
Set color for a select component .<br>
Parameter:<br>
String with hex value color or html macro color codes. <br>
**Example:**<br>
`$comboTecno->setColor('RED');`<br>
or
`$comboTecno->setColor('#00FF00');`<br>

### setDisable(\<boolean\>)
Sets a select component to showed as disable component.<br>
<br>
Parameter:<br>
boolean - true for disable, false for enable.<br>
**Example:**<br>
`$comboTecno->setDisable(true); `<br>


### setFunctionOnChange(\<script\>)
Set javascript code to be executed every time that user select option.<br>
Parameter:<br>
String with code of javascript. <br>
**Example:**<br>
`$comboTecno->setFunctionOnChange("selectTecno(this)"); // sending own html component as parameter `<br>


### setHeight(\<height\>)
Set height style param for a html select component .<br>
Parameter:<br>
String with height value. <br>
**Example:**<br>
`$comboTecno->setHeight('30px');`<br>


### setID(\<nameID\>)
Set select component id.<br>
Parameter:<br>
nameID - String value. <br>
**Example:**<br>
`$comboTecno->setID('userSelect');`<br>


### setMultiple(\<isMultiple\>)
Set select component to allow select multiple lines.<br>
Parameter:<br>
isMultiple - Boolean value. True for allow multiple selection<br>
**Example:**<br>
`$comboTecno->setMultiple(true);`<br>


### setName()
Sets name and ID for a select (combo) html compoment.<br>
Parameter:<br>
**Example:**<br>
`$comboTecno->setName("userSelect");`<br>

### setReadOnly(\<boolean\>)
Sets a select component to showed as read only.<br>
<br>
Parameter:<br>
boolean - true for read only, false for read and select.<br>
**Example:**<br>
`$comboTecno->setDisable(true); `<br>


### setTextAlign(\<align type\>)
Sets a select component with specified alignment.<br>
It will set text-align in style string. Then it can overload the text-align parameter inside a class.<br>
<br>
Parameter:<br>
align type - HTML text-aling Keyword css values (left, right, justified, center, etc ). you also can use non standard values ( -moz-center , inherit)
**Example:**<br>
`$comboTecno->setTextAlign("middle"); `<br>



### setValue(\<value\>)
Sets default value that will be showed for select component.<br>
The value must be added by addElement.<br>
Parameter:<br>
String with width value. <br>
**Example:**<br>
`$comboTecno->addElement ( "0", "Select Technology" ); ` <br>
`$comboTecno->addElement ( "3G", "3G" );` <br>
`$comboTecno->addElement ( "4G", "4G" );` <br>
`$comboTecno->addElement ( "5G", "5G" );` <br>
`$comboTecno->setValue ( "0" ); // Select Technology will be showed as default` <br>


### setWidth(\<width\>)
Set width style param for a html select component .<br>
Parameter:<br>
String with width value. <br>
**Example:**<br>
`$comboTecno->setWidth('300px');`<br>

### show()
Print html select component from T_COMBO object.<br>
<br>
Parameter:<br>
**Example:**<br>
`$comboTecno->show(); `<br>
