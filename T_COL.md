# T_COL
Object Cell table from a T_TABLE object.

## Basic Example:
$tTabMsg->set(0,1, "System Login");<br>
$tTabMsg->cell(0,1)->setWidth(450);<br>
 
## Methods

### _construct ()
Constructor T_COL object.<br>
Every cell is created automatically by T_TABLE set methods.

### getHeader()
Return if T_COL cell is a html table header cell or not.<br>
Return Type: Boolean<br>
Return true if T_COL is a header cell.<br>
**Example:**<br>
`$isHeader = $table->cell(0,2)->getHeader;`<br>

### setHeader(\<value\>)
Set col into a Header Row .<br>
Parameter:<br>
Boolean value. True sets col as header.<br>
**Example:**<br>
`$table->cell(0,2)->setHeader(true);`<br>
