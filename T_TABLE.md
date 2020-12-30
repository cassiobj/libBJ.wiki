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
$tTabMsg->set(0,0,"");<br>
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

### cell(\<row\>, \<col\>)
Return T_COL object (cell object) to manipulate.<br>
<br>
Parameter:<br>
row - Numeric value informing row position (starts at 0)<br>
col - Numeric value informing colum position (starts at 0)<br>
<br>
Return Type: T_COL Object<br>
<br>
**Example:**<br>
`$tableMessage->cell(0,1)->setName('tdMessage'); `<br>


### clear(\<row\>, \<col\>)
Clear data from table cell.<br>
<br>
Parameter:<br>
row - Numeric value informing row position (starts at 0)<br>
col - Numeric value informing colum position (starts at 0)<br>
**Example:**<br>
`$tTabUser->clear(2,1); `<br>

### display()
Print html table from table object.<br>
This function does the same as show() method does.<br>
<br>
Parameter:<br>
**Example:**<br>
`$tTabUser->display(); `<br>


### getAfterShow()
Return java script code that was inserted in setAfterShow .<br>
Return Type: String<br>
String with javascript code.<br>
**Example:**<br>
`$script = $table->getAfterShow();`<br>



### getBeforeShow()
Return java script code that was inserted in setBeforeShow .<br>
Return Type: String<br>
String with javascript code.<br>
**Example:**<br>
`$script = $table->getBeforeShow();`<br>


### getName()
Return html table name and id.<br>
Return Type:<br>
String with table name and id.<br>
**Example:**<br>
`$tableName = $table->getName();`<br>


### getBackgroundColor()
Get background color of html table.<br>
Return Type:<br>
String with hex value color or html macro color codes.<br>
**Example:**<br>
`$color=$table->getBackgroundColor();`<br>

### getBorder()
Return border line size html param for a html table.<br>
Return Type:<br>
String with table border value (the same value that you set)<br>
**Example:**<br>
`$sizeBorder= $table->getBorder();`<br>

### getCellSpacing()
Return cell spacing size of HTML table.<br>
Return Type: String<br>
String value with cell spacing size of HTML table. (the same that you set) <br>
**Example:**<br>
`$cellSpacing = $table->getCellSpacing();`<br>


### getClassHeader()
Return table header class(css).<br>
Return Type:<br>
String with class header name.<br>
**Example:**<br>
`$headerClass = $table->getClassHeader();`<br>

### getClass()
Return table class(css).<br>
Return Type:<br>
String with class name.<br>
**Example:**<br>
`$tableClass = $table->getClass();`<br>

### getClassHeader()
Return table header class(css).<br>
Return Type:<br>
String with class header name.<br>
**Example:**<br>
`$tableClass = $table->getClassHeader();`<br>

### getClassRowNormal()
Return table a alternate normal row class(css).<br>
Return Type:<br>
String with alternate normal row class name.<br>
**Example:**<br>
`$tableClass = $table->getClassRowNormal();`<br>

### getClassRowAlternate()
Return table another alternate normal row class(css).<br>
Return Type:<br>
String with another alternate normal row class name.<br>
**Example:**<br>
`$tableClass = $table->getClassRowAlternate();`<br>

### getColor()
Return table color.<br>
Return Type: String<br>
String with hex value color or html macro color codes. <br>
**Example:**<br>
`$color = $table->getColor();`<br>

### getHeight()
Return html table height.<br>
Return Type: String<br>
String with height value (the same value that you set)<br>
**Example:**<br>
`$tableHeight= $table->getHeight();`<br>

### getID()
Return html table ID.<br>
Return Type: String<br>
String with html table id.<br>
**Example:**<br>
`$tableID = $table->getID();`<br>

### getWidth()
Return html table width.<br>
Return Type: String <br>
String with widthvalue (the same value that you set)<br>
**Example:**<br>
`$tableWidth= $table->getWidth();`<br>

### set(\<row\>, \<col\>, \<content\> )
Insert content inside cell table object to be converted and printed on real time inside html TD cell.<br>
<br>
If programmer doenst inform all rows and cols positions, the table object inserts colspan and rowspan parameters automatically when html is printed.<br>
The content can be an object or data information (string or numeric as example) <br>
Parameter:<br>
row - Numeric value informing row position (starts at 0)<br>
col - Numeric value informing colum position (starts at 0)<br>
Content. <br>
**Example:**<br>
`$txtName = new T_TEXT("txtName", "TEXT", 60); `<br>
`$txtName->setClass("inputForm");`<br>
` `<br>
`$table->set(0,0, "Name: ") ;`<br>
`$table->set(0,1, $txtName ) ;`<br>
or<br>
`$tTabMessage = new T_TABLE(); // create table for show messages via javascript `<br> 
`$tTabMessage->set(0,0, 'Message: '); `<br>
`$tTabMessage->set(0,1, ' '); `<br>
`$tTabMessage->cell(0,1)->setName('tdMessage'); // giving a name for a cell to manipulate via javascript  `<br>
` `<br>
` `<br>
`$tableForm->set(0,0, "Name: ") ; // Set label string into object cell `<br>
`$tableForm->set(0,1, $txtName ) ; // Set input object inside object cell     `<br>
`$tableForm->set(1,0, $tTabMessage ) ; // Set tTabMessage object inside object cell  `<br>
` `<br>
` `<br>
`$tableForm->show(); // print tableForm table html and all its content ` <br>

### setAfterShow(\<script\>)
Insert javascript code after table html printed .<br>
Parameter:<br>
String with code of javascript. <br>
**Example:**<br>
`$table->setAfterShow(" alert('Table html print executed'); ") ;`<br>


### setBeforeShow(\<script\>)
Insert javascript code before table html show .<br>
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
`$table->setBeforeShow($script);`<br>

### setBackgroundColor(\<color\>)
Set background color of html table.<br>
Parameter:<br>
Color - string with hex value color or html macro color codes.<br>
**Example:**<br>
`$table->setBackgroundColor("BLUE");`<br>

### setBootstrap(\<isBootStrap\>)
Set bootstrap parameter on for object T_TABLE.<br>
Parameter:<br>
isBootStrap - Boolean value. True is bootstrap parameter on. <br>
**Example:**<br>
`$table->setBootstrap(true);`<br>

### setBorder(\<value\>)
Set border line size html param for a html table .<br>
Parameter:<br>
String with size line value. <br>
**Example:**<br>
`$table->setBorder('1px');`<br>

### setCellSpacing(\<value\>)
Set cell spacing size value of HTML table .<br>
Parameter:<br>
String with cell spacing size of HTMML table. <br>
**Example:**<br>
`$table->setCellSpacing('1px');`<br>


### setClass(\<class\>)
Set table class(css).<br>
Parameter:<br>
class - String with css class name. <br>
**Example:**<br>
`$table->setClass('mainTable');`<br>

### setClassHeader(\<class\>)
Set table header class(css).<br>
Parameter:<br>
class - String with css class name. <br>
**Example:**<br>
`$table->setClassHeader('headerList');`<br>


### setColor(\<color\>)
Set color for a table .<br>
Parameter:<br>
String with hex value color or html macro color codes. <br>
**Example:**<br>
`$table->setColor('RED');`<br>
or
`$table->setColor('#00FF00');`<br>

### setClassRowAlternate(\<class\>)
Set row table class(css) for a line in alternate row style .<br>
Parameter:<br>
class - String with css class name. <br>
**Example:**<br>
`$table->setClassRowNormal('rowDark');`<br>

### setClassRowNormal(\<class\>)
Set row table class(css) for a line in alternate row style .<br>
Parameter:<br>
class - String with css class name. <br>
**Example:**<br>
`$table->setClassRowNormal('rowWhite');`<br>


### setColTextAlign(\<row\>, \<col\>, \<align type\>)
Sets a cell with specified alignment.<br>
It will set text-align in style string. Then it can overload the text-align parameter inside a class.<br>
<br>
Parameter:<br>
row - Numeric value informing row position (starts at 0)<br>
col - Numeric value informing colum position (starts at 0)<br>
align type - HTML text-aling Keyword css values (left, right, justified, center, etc ). you also can use non standard values ( -moz-center , inherit)
**Example:**<br>
`$tTabUser->set(2,1, "Name: "); `<br>
`$tTabUser->setColTextAlign(2,1, "right"); `<br>


### setHeader(\<row\>, \<col\>, \<content\> )
Insert content inside cell header table object to be converted and printed on real time inside html TH cell.<br>
<br>
If programmer doenst inform all rows and cols positions, the table object inserts colspan and rowspan parameters automatically also for TH when html is printed.<br>
The content can be an object or data information (string or numeric as example) <br>
Parameter:<br>
row - Numeric value informing row position (starts at 0)<br>
col - Numeric value informing colum position (starts at 0)<br>
Content. <br>
**Example:**<br>
`$tTabUser = new T_TABLE(); // create table for show messages via javascript `<br> 
`$tTabUser->setHeader(0,0, 'ID'); `<br>
`$tTabUser->setHeader(0,1, 'Name'); `<br>
`$tTabUser->setHeader(0,2, 'Zip Code'); `<br>

### setHeight(\<height\>)
Set height html param for a html table .<br>
Parameter:<br>
String with height value. <br>
**Example:**<br>
`$table->setHeight('300px');`<br>
or
`$table->setHeight('50%');`<br>

### setHover(\<isHover\>)
Set table as hover table for bootstrap mode.<br>
Parameter:<br>
isStripped - Boolean value. True is on. <br>
**Example:**<br>
`$table->setHover(true);`<br>

### setID(\<nameID\>)
Set html table id.<br>
Parameter:<br>
nameID - String value. <br>
**Example:**<br>
`$table->setID('mainTable');`<br>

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

### setWidth(\<width\>)
Set width html param for a html table .<br>
Parameter:<br>
String with width value. <br>
**Example:**<br>
`$table->setWidth('300px');`<br>
or
`$table->setWidth('50%');`<br>

### show()
Print html table from table object.<br>
This function does the same as display() method does.<br>
<br>
Parameter:<br>
**Example:**<br>
`$tTabUser->show(); `<br>
