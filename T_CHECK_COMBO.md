# T_CHECK_COMBO
Object to create combo(select html) with checkbox options.

## Basic Example:
$comboFilter = new T_CHECK_COMBO();<br>
$comboFilter->setName("comboFilter");<br>
$comboFilter->addTitle("Type");<br>
$comboFilter->addOption("Type", "1", "Circle");<br>
$comboFilter->addOption("Type", "2", "Square");<br>
$comboFilter->addTitle("Color");<br>
$comboFilter->addOption("Color", "GREEN", "Green Color");<br>
$comboFilter->addOption("Color", "RED", "Red Color");<br>

$comboFilter->show();

## Methods

### _construct ()
Constructor T_CHECK_COMBOobject.<br>
Parameter:<br>
none<br>
**Example:**<br>
`$comboFilter=new T_CHECK_COMBO(); `<br>



### addOption(\<title\>, \<key\>, \<text\>)
Add option line inside select (combo).<br>
Every option must be added under a title group.<br>
Parameter:<br>
Title - String informing.<br>
**Example:**<br>
`$comboFilter->addTitle("Color");`<br>
`$comboFilter->addTitle("Type");`<br>
`$comboFilter->addOption("Type", "1", "Circle");`<br>
`$comboFilter->addOption("Type", "2", "Square");`<br>
`$comboFilter->addTitle("Color");`<br>
`$comboFilter->addOption("Color", "GREEN", "Green Color");`<br>
`$comboFilter->addOption("Color", "RED", "Red Color");`<br>


### addTitle(\<title\>)
Add title line inside select (combo) and controls filter groups.<br>
Users cannot check or uncheck title lines.<br>
Every option must be added under a title group.<br>
Parameter:<br>
Title - String informing.<br>
**Example:**<br>
`$comboFilter->addTitle("Color");`<br>
`$comboFilter->addTitle("Type");`<br>
`$comboFilter->addOption("Type", "1", "Circle");`<br>
`$comboFilter->addOption("Type", "2", "Square");`<br>
`$comboFilter->addTitle("Color");`<br>
`$comboFilter->addOption("Color", "GREEN", "Green Color");`<br>
`$comboFilter->addOption("Color", "RED", "Red Color");`<br>


### getBackgroundColor()
Get background color of select component.<br>
Return Type:<br>
String with hex value color or html macro color codes.<br>
**Example:**<br>
`$color=$comboFilter->getBackgroundColor();`<br>

### getClass()
Return select component class(css).<br>
Return Type:<br>
String with class name.<br>
**Example:**<br>
`$comboTecno->setClass($comboFilter->getClass());`<br>


### getClassButtonChecked()
Return class(css) name given for buttons that will be created on panel set by setPanelChecked.<br>
Return Type: String <br>
String with class name .<br>
**Example:**<br>
`$class= $comboFilter->getClassButtonChecked();`<br>

### getColor()
Return select component color.<br>
Return Type: String<br>
String with hex value color or html macro color codes. <br>
**Example:**<br>
`$color = $comboFilter->getColor();`<br>

### getDisabled()
Return if select component is set as disabled or not.<br>
Return Type: Boolean<br>
true for disable, false for enable<br>
**Example:**<br>
`$disabled= $comboFilter->getDisabled();`<br>

### getHeight()
Return select component height style parameter.<br>
Return Type: String<br>
String with height value (the same value that you set)<br>
**Example:**<br>
`$height= $comboFilter->getHeight();`<br>


### getID()
Return html select component ID.<br>
Return Type: String<br>
String with id.<br>
**Example:**<br>
`$nameID = $comboFilter->getID();`<br>

### getName()
Return name and id select component.<br>
Return Type: String<br>
String with name.<br>
**Example:**<br>
`$name = $comboFilter->getName();`<br>

### getPainelChecked()
Return name html element set in setPanelChecked.<br>
Return Type: String <br>
String html element name.<br>
**Example:**<br>
`$name= $comboFilter->getPainelChecked();`<br>
		
### getTextAlign()
Return html select component text-align style parameter.<br>
Return Type: String <br>
String with HTML text-aling Keyword css value
**Example:**<br>
`$alignment = $comboFilter->getTextAlign();`<br>
		

### getWidth()
Return select component style width parameter.<br>
Return Type: String <br>
String with widthvalue (the same value that you set)<br>
**Example:**<br>
`$width= $comboFilter->getWidth();`<br>


### setBackgroundColor(\<color\>)
Set background color of html select component.<br>
Parameter:<br>
Color - string with hex value color or html macro color codes.<br>
**Example:**<br>
`$comboFilter->setBackgroundColor("BLUE");`<br>

### setClass(\<class\>)
Set select component class(css).<br>
Parameter:<br>
class - String with css class name. <br>
**Example:**<br>
`$comboFilter->setClass('blueSelect');`<br>

### setClassButtonChecked(\<class\>)
Set class(css) name for buttons that will be created on panel set by setPanelChecked.<br>
Parameter:<br>
class - String with css class name. <br>
**Example:**<br>
`$comboFilter->getClassButtonChecked("buttonFilter"); `<br>

### setColor(\<color\>)
Set color for a select component .<br>
Parameter:<br>
String with hex value color or html macro color codes. <br>
**Example:**<br>
`$comboFilter->setColor('RED');`<br>
or
`$comboFilter->setColor('#00FF00');`<br>


### setDisable(\<boolean\>)
Sets a select component to showed as disable component.<br>
<br>
Parameter:<br>
boolean - true for disable, false for enable.<br>
**Example:**<br>
`$comboFilter->setDisable(true); `<br>

### setFunctionOnChange(\<script\>)
Set javascript code to be executed every time that user select option from list.<br>
Parameter:<br>
String with code of javascript. <br>
**Example:**<br>
`$comboFilter->setFunctionOnChange("selectFilter(this)"); // sending own html component as parameter `<br>

### setHeight(\<height\>)
Set height style param for a html select component .<br>
Parameter:<br>
String with height value. <br>
**Example:**<br>
`$comboFilter->setHeight('30px');`<br>

### setID(\<nameID\>)
Set select component id.<br>
Parameter:<br>
nameID - String value. <br>
**Example:**<br>
`$comboFilter->setID('filterSelect');`<br>

### setName(\<name\>)
Sets name and ID for a select (combo) html compoment.<br>
Parameter:<br>
name - string name parameter<br>
**Example:**<br>
`$comboFilter->setName("filterSelect");`<br>


### setPanelChecked(\<html place\>)
Set a place, that can be a table cell or a div, where for each option checked inside select element has a button(with text option information) to disable check option<br>
You must inform html id element .<br>
Parameter:<br>
String - Name that you give for html element (by setName method).<br>
**Example:**<br>
`$comboFilter->setPanelChecked("tdFilters"); // the TD tag (named as tdFilters) can be created using T_TABLE object and giving name (tdFilters ,obviously) for a cell`<br>

### setReadOnly(\<boolean\>)
Sets a select component to be showed as read only.<br>
<br>
Parameter:<br>
boolean - true for read only, false for read and select.<br>
**Example:**<br>
`$comboFilter->setDisable(true); `<br>

### setTextAlign(\<align type\>)
Sets a select component with specified alignment.<br>
It will set text-align in style string. Then it can overload the text-align parameter inside a class.<br>
<br>
Parameter:<br>
align type - HTML text-aling Keyword css values (left, right, justified, center, etc ). you also can use non standard values ( -moz-center , inherit)
**Example:**<br>
`$comboFilter->setTextAlign("middle"); `<br>


### setWidth(\<width\>)
Set width style param for a html select component .<br>
Parameter:<br>
String with width value. <br>
**Example:**<br>
`$comboFilter->setWidth('300px');`<br>

### show()
Print html select component from T_COMBO object.<br>
<br>
Parameter:<br>
**Example:**<br>
`$comboFilter->show(); `<br>

