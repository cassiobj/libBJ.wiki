# T_BUTTON
Object for button html table.

## Basic Example:

$tBtLogin=new T_BUTTON("btOk", "OK");<br>
$tBtLogin->setClass("buttonEnter");<br>
$tBtLogin->setWidth(60);<br>
$tBtLogin->setSubmitForm($tForm, "frmLogin.php", "checkLogin");<br>

 
## Methods

### _constructor (\<buttonNameID\>, \<text button\>)
Constructor parameters to declare T_TABLE object.<br>
Parameters:<br>
buttonNameID - String with name and id button.<br>
text button - String with text showed on button.<br>
**Example:**<br>
`$tBtLogin=new T_BUTTON("btOk", "OK");`<br>

### setBackButton()
Sets button for back history action.<br>
Parameter:<br>
**Example:**<br>
`$tBtBack=new T_BUTTON("btBack", "Back");`<br>
`$tBtBack->setBackButton();`<br>

### setSubmitForm(\<form object\>, \<link for webpage\>, \<name javascript function\> )
Sets button parameter for submit action.<br>
Parameter:<br>
form object - Object T_FORM previous created.<br>
link for webpage - String with adress for page.<br>
name javascript function - String with name of javascript function that will be executed when button is pressed.<br>
**Example:**<br>
`$tBtLogin=new T_BUTTON("btOk", "OK");`<br>
`$tBtLogin->setSubmitForm($tForm, "frmLogin.php", "checkLogin");`<br>
