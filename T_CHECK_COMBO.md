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
Constructor T_COL object.<br>
Every cell is created automatically by T_TABLE set methods.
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




### getPainelChecked()
Return name html element set in setPanelChecked.<br>
Return Type: String <br>
String html element name.<br>
**Example:**<br>
`$name= $comboFilter->getPainelChecked();`<br>


### getClassButtonChecked()
Return class(css) name given for buttons that will be created on panel set by setPanelChecked.<br>
Return Type: String <br>
String with class name .<br>
**Example:**<br>
`$class= $comboFilter->getClassButtonChecked();`<br>


		
		

### getWidth()
Return button style width parameter.<br>
Return Type: String <br>
String with widthvalue (the same value that you set)<br>
**Example:**<br>
`$width= $btCancel->getWidth();`<br>

### setClassButtonChecked(\<class\>)
Set class(css) name for buttons that will be created on panel set by setPanelChecked.<br>
Parameter:<br>
class - String with css class name. <br>
**Example:**<br>
`$comboFilter->getClassButtonChecked("buttonFilter"); `<br>


### setPanelChecked(\<html place\>)
Set a place, that can be a table cell or a div, where for each option checked inside select element has a button(with text option information) to disable check option<br>
You must inform html id element .<br>
Parameter:<br>
String - Name that you give for html element (by setName method).<br>
**Example:**<br>
`$comboFilter->setPanelChecked("tdFilters"); // the TD tag (named as tdFilters) can be created using T_TABLE object and giving name (tdFilters ,obviously) for a cell`<br>

