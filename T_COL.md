# T_COL
Object Cell table from a T_TABLE object.

## Basic Example:
$tTabMsg->set(0,1, "System Login");<br>
$tCol = $tTabMsg->cell(0,1);<br>
$tCol->setWidth(450);<br>
 
## Methods

### _construct ()
Constructor T_COL object.<br>
Every cell is created automatically by T_TABLE set methods.

### getBackgroundColor()
Get background color of html cell table.<br>
Return Type:<br>
String with hex value color or html macro color codes.<br>
**Example:**<br>
`$color = $table->cell(0,0)->getBackgroundColor();`<br>

### getClass()
Return cell table class(css) name .<br>
Return Type:<br>
String with class name.<br>
**Example:**<br>
`$tableClass = $table->getClass();`<br>

### getColor()
Return cell table color.<br>
Return Type: String<br>
String with hex value color or html macro color codes. <br>
**Example:**<br>
`$color = $table->cell(0,0)->getColor();`<br>

### getHeader()
Return if T_COL cell is a html table header cell or not.<br>
Return Type: Boolean<br>
Return true if T_COL is a header cell.<br>
**Example:**<br>
`$isHeader = $table->cell(0,2)->getHeader;`<br>

### getHeight()
Return html cell table height.<br>
Return Type: String<br>
String with height value (the same value that you set)<br>
**Example:**<br>
`$height= $table->cell(0,0)->getHeight();`<br>

### getID()
Return html cell table ID.<br>
Return Type: String<br>
String with html cell table id.<br>
**Example:**<br>
`$cellID = $table->cell(10,0)->getID();`<br>

### getName()
Return the name of cell table set before.<br>
Return Type: String<br>
String with cell name.<br>
**Example:**<br>
`$nameCell = $table->cell(0,2)->getName;`<br>

### setBackgroundColor(\<color\>)
Set background color of html cell table.<br>
Parameter:<br>
Color - string with hex value color or html macro color codes.<br>
**Example:**<br>
`$color=$table->cell(0,0)->getBackgroundColor();`<br>

### setClass(\<class\>)
Set cell table class(css) name.<br>
Parameter:<br>
class - String with css class name. <br>
**Example:**<br>
`$table->cell(0,0)->setClass('headerClass');`<br>

### setColor(\<color\>)
Set color for a cell table .<br>
Parameter:<br>
String with hex value color or html macro color codes. <br>
**Example:**<br>
`$table->cell(0,0)->setColor('RED');`<br>
or
`$table->cell(0,0)->setColor('#00FF00');`<br>

### setCursor(\<cursor\>)
Set cursor style for a html cell (work as hint message).<br>
Parameter: String<br>
String with css keyword for a cursor (pointer, auto, etc) .<br>
**Example:**<br>
`$table->cell(0,2)->setCursor("pointer");`<br>

### setHeader(\<value\>)
Set col into a Header Row .<br>
Parameter:<br>
Boolean value. True sets col as header.<br>
**Example:**<br>
`$table->cell(0,2)->setHeader(true);`<br>

### setHeight(\<height\>)
Set height for a html cell table .<br>
Parameter:<br>
String with height value. <br>
**Example:**<br>
`$table->cell(0,0)->setHeight('300px');`<br>
or
`$table->cell(0,0)->setHeight('50%');`<br>

### setID(\<nameID\>)
Set html cell table id.<br>
Parameter:<br>
nameID - String value. <br>
**Example:**<br>
`$table->cell(10,0)->setID('tdMessage');`<br>

### setName(\<name\>)
Set name and id for a html cell table.<br>
Parameter: String<br>
String with cell name.<br>
**Example:**<br>
`$table->cell(0,0)->setName("tdCol0");`<br>
