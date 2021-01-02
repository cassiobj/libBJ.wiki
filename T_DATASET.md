# T_DATASET
Object for mysql dataset.<br>
Object for execute and manipulate querys records.<br>


## Basic Example:

$conn = new T_CONEXAO ( '192.168.15.4', 'maint", "esd#2857", "users" ); <br>
$TUsers = new T_DATASET($conn);  <br>
$TUsers->query("select name, address, zipCode from logins"); <br>
 <br>
 <br>
while ($TUsers->fetchRow() ) <br>
{ <br>
	echo "{$TUsers->getField('name')} <br>";  <br>
	echo $TUsers->getField('address') . "<br>"; <br>	
}


## Methods

### _construct (\<connectionObject\>)
Constructor T_DATASET.<br>
Parameter: Object<br>
T_CONEXAO object <br>
**Example:**<br>
`$TAddress=new T_DATASET($conn); // $conn is a T_CONEXAO object `<br>



### eof()
Indicates if cursor reach end of cursor lines.<br>
Return Type:Boolean<br>
True if no more data to fetched. False if next line exists.<br>
**Example:**<br>
`if ($TUsers->eof())`<br>
`break;`<br>


### bof()
Indicates if fetch cursor is pointing to first line of cursor lines.<br>
Return Type:Boolean<br>
True if cursor is pointing to first register. False if not.<br>
**Example:**<br>
`if ($TUsers->bof())`<br>
` continue;`<br>


### fetchRow()
Fetch next row from mysql cursor created automatically by query() method.<br>
Return Type:Boolean<br>
True if method catch other register. False if reach end of registers.<br>
**Example:**<br>
`while ($TUsers->fetchrow())`<br>
`{`<br>
`	echo  $TUsers->getField('name') . '<br>' ; `<br>
`}`<br>


### getField(\<field\>)
Return data from fetched row.<br>
Parameter: String<br>
field = String with field name.<br>
Return Type: DATA<br>
Data can be string or numeric.<br>
**Example:**<br>
`while ($TUsers->fetchrow())`<br>
`{`<br>
`	echo  $TUsers->getField('name') . '<br>' ; `<br>
`}`<br>


### getLastID()
Return your last ID(primary key) register saved in table.<br>
You must use same conexion session to get ID from your last data inserted into a table. <br>
Return Type:Boolean<br>
True if method catch other register. False if reach end of registers.<br>
**Example:**<br>
`$TUsers->query("insert into users (name, zipCode) values ('John Clark', '211221')"); // the table has idUser as autoincrement field `<br>
`$idUser = $TUsers->getLastID(); // return last primary key inserted in this session, which was idUsers from users table`<br>


### recno(\<line\>)
Sets or return registers cursor line in fetch process.<br>
Starts at 0. <br>
Parameter: Numeric<br>
line = Line.<br>
Return Type: Integer <br>
Number with actual cursor line in fetch position.<br>
**Example:**<br>
`$row= $TAddress->recno();`<br>
or
`$TAddress->recno( $TAddress->recordCount() - 1 ); // sets to last cursor line`<br>


### recordCount()
Return total rows returned by query.<br>
Return Type: Integer <br>
Number with total rows count returned by query.<br>
**Example:**<br>
`$totalRecords= $TAddress->recordCount();`<br>
