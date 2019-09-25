# How to Start

* ## Directory Structure
For use libBJ in your site, the better way to do that is creating a single structure composed in follow form.

**\/\<www\>** (www root directory) <br>
**\/\<www\>\/lib** (libBJ content inside of root directory of your web content) <br>
**\/\<www\>\/scripts** (directory where will be saved javascript files and other libs)

* ## Hello World test

For the first test, create a file (test.php for instance) into the \<www\> directory with follow content:

\<\?php  
require \"lib\/libBJ.php\"\;


\$tHTML = T_HTML::getInstance()\;

\$tHTML->setTitle(\"Hello World\")\;<br>
\$tHTML->setCharset(\"UTF-8\")\;<br>

\$tHTML->initShow()\;<br>
\$tHTML->showHead()\;<br>
\$tHTML->openBody()\;<br>

echo \"Hello World\"\;<br>


\$tHTML->closeBody()\;<br>
\$tHTML->endShow()\;<br>


\?\>