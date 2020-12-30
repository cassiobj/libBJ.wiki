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

### clear()
Clear data from table cell.<br>
<br>
Parameter:<br>
**Example:**<br>
`$tTabUser->set(2,1)->clear(); `<br>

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

### getColSpan()
Return html cell table colspan parameter.<br>
Return Type: String <br>
String with colspan table cell parameter (the same value that you set)<br>
**Example:**<br>
`$colspan = $table->cell(0,0)->getColSpan();`<br>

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

### getWidth()
Return html cell table width.<br>
Return Type: String <br>
String with width value (the same value that you set)<br>
**Example:**<br>
`$width = $table->cell(0,0)->getWidth();`<br>

### getTextAlign()
Return html cell table text-align style parameter.<br>
Return Type: String <br>
String with HTML text-aling Keyword css value
**Example:**<br>
`$alignment = $table->cell(0,0)->getTextAlign();`<br>

### getVerticalAlign()
Return html cell table vertical-align style parameter.<br>
Return Type: String <br>
String with HTML vertical-align Keyword css value
**Example:**<br>
`$alignment = $table->cell(0,0)->getVerticalAlign();`<br>

### set(\<content\> )
Insert content inside cell table object to be converted and printed on real time inside html TD cell.<br>
<br>
The content can be an object or data information (string or numeric as example) <br>
Parameter:<br>
Content. <br>
**Example:**<br>
`$txtName = new T_TEXT("txtName", "TEXT", 60); `<br>
`$txtName->setClass("inputForm");`<br>
` `<br>
`$table->set(0,0, "Name: ") ;`<br>
`$table->cell(0,0)->set($txtName ) ; // append value in cell and label and field will be printed in same cell table `<br> 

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

### setColSpan(\<width\>)
Set html param for a specified html cell table colspan.<br>
Parameter:Numeric<br>
Integer number with colspan number. <br>
**Example:**<br>
`$table->cell(0,0)->setColSpan(2);`<br>

### setCursor(\<cursor\>)
Set cursor style for a html cell (work as hint message).<br>
Parameter: String<br>
String with css keyword for a cursor (pointer, auto, etc) .<br>
**Example:**<br>
`$table->cell(0,2)->setCursor("pointer");`<br>

### setFunctionOnClick(\<script\>)
Set javascript code for on click event on a cell table .<br>
Parameter:<br>
String with code of javascript. <br>
**Example:**<br>
`$script=<<<EOT`<br>
`var today_date= new Date()`<br>
`var month=today_date.getMonth()`<br>
`var today=today_date.getDate()`<br>
`var year=today_date.getFullYear()`<br>
` `<br>
`var months = new Array("Jan", "Feb", "Mar", "Apr", "May", "Jun","Jul", "Aug", "Sep", "Oct", "Nov", "Dec");`<br>
` `<br>
` `<br>
`alert(months[month] + " " + today +  "st, " + year);`<br>
`EOT;`<br>
` `<br>
`$table->cell($line, 2)->setFunctionOnClick($script);`<br>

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

### setTextAlign(\<align type\>)
Sets a cell table with specified alignment.<br>
It will set text-align in style string. Then it can overload the text-align parameter inside a class.<br>
<br>
Parameter:<br>
align type - HTML text-aling Keyword css values (left, right, justified, center, etc ). you also can use non standard values ( -moz-center , inherit)
**Example:**<br>
`$tTabUser->cell(0,0)->setTextAlign("middle"); `<br>

### setTitle(\<title\>)
Set title for a html cell table (hint message).<br>
Parameter:<br>
String with title message. <br>
**Example:**<br>
`$table->cell(0,0)->setTitle('User Information');`<br>

### setVerticalAlign(\<align type\>)
Sets a cell table with specified alignment.<br>
It will set text-align in style string. Then it can overload the text-align parameter inside a class.<br>
<br>
Parameter:<br>
align type - HTML vertical-align Keyword css values (left, right, justified, center, etc ).
**Example:**<br>
`$tTabUser->cell(0,0)->setVerticalAlign("center"); `<br>

### setWidth(\<width\>)
Set width html param for a html cell table .<br>
Parameter:<br>
String with width value. <br>
**Example:**<br>
`$table->cell(0,0)->setWidth('300px');`<br>
or
`$table->cell(0,0)->setWidth('50%');`<br>