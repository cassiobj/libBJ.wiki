# T_BUTTON
Object for button html table.

## Basic Example:

$tBtLogin=new T_BUTTON("btOk", "OK");<br>
$tBtLogin->setClass("buttonEnter");<br>
$tBtLogin->setWidth(60);<br>
$tBtLogin->setSubmitForm($tForm, "frmLogin.php", "checkLogin");<br>
$tBtLogin->show();
 
## Methods

### _constructor (\<buttonNameID\>, \<text button\>)
Constructor parameters to declare T_TABLE object.<br>
Parameters:<br>
buttonNameID - String with name and id button.<br>
text button - String with text showed on button.<br>
**Example:**<br>
`$tBtLogin=new T_BUTTON("btOk", "OK");`<br>

### getBackgroundColor()
Get background color of button.<br>
Return Type:<br>
String with hex value color or html macro color codes.<br>
**Example:**<br>
`$color=$btOK->getBackgroundColor();`<br>
		
### getClass()
Return button class(css).<br>
Return Type:<br>
String with class name.<br>
**Example:**<br>
`$btSave->setClass($btOK->getClass());`<br>

### getColor()
Return button color.<br>
Return Type: String<br>
String with hex value color or html macro color codes. <br>
**Example:**<br>
`$color = $btCancel->getColor();`<br>

### getDisabled()
Return if button is set as disabled or not.<br>
Return Type: Boolean<br>
true for disable, false for enable<br>
**Example:**<br>
`$disabled= $btCancel->getDisabled();`<br>


### getHeight()
Return button height style parameter.<br>
Return Type: String<br>
String with height value (the same value that you set)<br>
**Example:**<br>
`$height= $btCancel->getHeight();`<br>

### getID()
Return html button ID.<br>
Return Type: String<br>
String with html table id.<br>
**Example:**<br>
`$idButton = $btOK->getID();`<br>
		
### getName()
Return name and id button.<br>
Return Type: String<br>
String with name button value.<br>
**Example:**<br>
`$name = $btOK->getName();`<br>

### getTextAlign()
Return html button text-align style parameter.<br>
Return Type: String <br>
String with HTML text-aling Keyword css value
**Example:**<br>
`$alignment = $btList->getTextAlign();`<br>

### getWidth()
Return button style width parameter.<br>
Return Type: String <br>
String with widthvalue (the same value that you set)<br>
**Example:**<br>
`$width= $btCancel->getWidth();`<br>

### setBackgroundColor(\<color\>)
Set background color of html button.<br>
Parameter:<br>
Color - string with hex value color or html macro color codes.<br>
**Example:**<br>
`$btOK->setBackgroundColor("BLUE");`<br>

### setClass(\<class\>)
Set button class(css).<br>
Parameter:<br>
class - String with css class name. <br>
**Example:**<br>
`$btOk->setClass('buttonOK');`<br>

### setColor(\<color\>)
Set color for a button .<br>
Parameter:<br>
String with hex value color or html macro color codes. <br>
**Example:**<br>
`$BTCancel->setColor('RED');`<br>
or
`$btList->setColor('#00FF00');`<br>

### setDisable(\<boolean\>)
Sets a button to showed as disable button.<br>
<br>
Parameter:<br>
boolean - true for disable, false for enable.<br>
**Example:**<br>
`$btOK->setDisable(true); `<br>



### setFunctionOnClick(\<script\>)
Set javascript code for on click event on a button.<br>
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
`$btShowDate->setFunctionOnClick($script);`<br>


### setHeight(\<height\>)
Set height style param for a html button .<br>
Parameter:<br>
String with height value. <br>
**Example:**<br>
`$btOk->setHeight('30px');`<br>

### setID(\<nameID\>)
Set html button id.<br>
Parameter:<br>
nameID - String value. <br>
**Example:**<br>
`$btOK->setID('btOK');`<br>

### setName(\<name\>)
Sets name and ID for a button.<br>
Parameter:<br>
Name - String with name.<br> 
**Example:**<br>
`$tBtBack=new T_BUTTON("btBack", "Back");`<br>
`$tBtBack->setName("btBackHistory"); // re-setting name `<br>

		
### setTextAlign(\<align type\>)
Sets a button with specified alignment.<br>
It will set text-align in style string. Then it can overload the text-align parameter inside a class.<br>
<br>
Parameter:<br>
align type - HTML text-aling Keyword css values (left, right, justified, center, etc ). you also can use non standard values ( -moz-center , inherit)
**Example:**<br>
`$btYear->setTextAlign("middle"); `<br>


### setWidth(\<width\>)
Set width style param for a html button .<br>
Parameter:<br>
String with width value. <br>
**Example:**<br>
`$btOk->setWidth('300px');`<br>

### show()
Print html button from button object.<br>
<br>
Parameter:<br>
**Example:**<br>
`$btOk->show(); `<br>
