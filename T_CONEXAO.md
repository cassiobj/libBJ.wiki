# T_CONEXAO
Object for MYSQL connection.

## Basic Example:
<br>
$conn = new T_CONEXAO ( '192.168.15.4', $dbUser, $dbPass, $dbName );<br>
$conn->connect ();<br>
 <br>
## Methods

### _constructor (\<host\>, \<user\>, \<password\>, \<schema\>)
Constructor parameters to declare T_CONEXAO object.<br>
Parameters:<br>
host - String with ip or name of server. You can inform port using host:port .<br>
user - String with user.<br>
password - String with password.<br>
schema - String with name of database schema to connect .<br>
**Example:**<br>
`$conn = new T_CONEXAO (); // if programmer needs to set parameters after `<br>
or<br>
`$conn = new T_CONEXAO ( '192.168.15.4', 'maint", "esd#2857", "products" );`<br>

### connect()
Execute connection to mysql database
Return Type: <br>
**Example:**<br>
`$name = $conn->connect();`<br>


### disconnect()
Execute disconnection from mysql database
Return Type: <br>
**Example:**<br>
`$name = $conn->disconnect();`<br>


### getDatabase()
Return database schema name set from T_CONEXAO object.<br>
Return Type: String<br>
String with database schema name.<br>
**Example:**<br>
`$name = $conn->getDatabase();`<br>


### getHost()
Return host adrress set from T_CONEXAO object.<br>
Return Type: String<br>
String with host name or ip.<br>
**Example:**<br>
`$host = $conn->getHost();`<br>

### getPassword()
Return user password set from T_CONEXAO object.<br>
Return Type: String<br>
String with password.<br>
**Example:**<br>
`$passwd = $conn->getPassword();`<br>


### getUserName()
Return user database set from T_CONEXAO object.<br>
Return Type: String<br>
String with user.<br>
**Example:**<br>
`$passwd = $conn->getUserName();`<br>

### setDatabase(\<database\>)
Set database schema .<br>
Parameter:<br>
schema - String with name of database schema to connect .<br>
**Example:**<br>
`$conn->setDatabase('account');`<br>

### setHost(\<host\>)
Set host address connection .<br>
Parameter:<br>
host - String with ip or name of server. You can inform port using host:port .<br>
**Example:**<br>
`$conn->setHost('account');`<br>

### setPassword(\<password\>)
Set database schema .<br>
Parameter:<br>
password - String with ip or name of server. You can inform port using host:port .<br>
**Example:**<br>
`$conn->setPassword('esd#2857');`<br>

### setUserName(\<user\>)
Set database schema .<br>
Parameter:<br>
user - String with user.<br>
**Example:**<br>
`$conn->setUserName('maint');`<br>

