# T_HTML Component

Base object that will create all html tag elements, since headers to script and files declarations.

## Basic Example:

\<?php <br>
require "lib/libBJ.php";

$tHTML = T_HTML::getInstance();

$tHTML->setTitle("Hello World");<br>
$tHTML->setCharset("UTF-8");

// all others T_HTML component settings must be set here before start any init and display methods.

$tHTML->initShow();<br>
$tHTML->showHead();<br>
$tHTML->openBody();<br>

// Display here other components and/or scripts details.

$tHTML->closeBody();<br>
$tHTML->endShow();<br>
?>


## Methods

### addCSSFile (\<alias\>, \<file\>)
Add into T_HTML some Style CSS file declaration .<br>
**Example:**<br>
`$tHTML->addCSSFile("boot_cs", "bootstrap-3.3.7-dist/css/bootstrap.min.css");`

### addScriptFile (\<alias\>, \<file\>)
Add into T_HTML some javascript file declaration .<br>
**Example:**<br>
`$tHTML->addScriptFile("jquery", "scripts/jquery-1.11.0.js");`

### addViewPort (\<String\>)
Inform T_HTML component which kind viewport will be used in site. It can be used for design responsible sites.<br>
**Example:**<br>
`$tHTML->addViewPort("width=device-width, initial-scale=1");`

### closeAllBody ()
Close all bodys opened.<br>
**Example:**<br>
`$tHTML->closeAllBody();`

### closeBody ()
Close last body opened.<br>
**Example:**<br>
`$tHTML->closeBody();`

### endShow ()
Close html tags.<br>
**Example:**<br>
`$tHTML->endShow();`


### initShow ()
Show inits html tags.<br>
**Example:**<br>
`$tHTML->initShow();`


### openBody ([name/id body])
Show body html tag. Name/id is optional.<br>
You can open more than one body per page, including nested body calls.
**Example:**<br>
`$tHTML->opendBody();` or `$tHTML->opendBody("mainBody");`


### setBackgroundBody (\<string color\>)
Set background color.<br>
**Example:**<br>
`$tHTML->setStyleBody("black");` or `$tHTML->setStyleBody("#39364f");`

### setStyleBody (\<class\>)
Set class style body.<br>
**Example:**<br>
`$tHTML->setStyleBody("bodyHelloWorld");`


### setTitle (\<String\>)
Inform T_HTML component the title page that will be showed over navigator tab bar.<br>
**Example:**<br>
`$tHTML->setTitle("Hello World Page");`

### showHead ()
Show all headers html tags.<br>
**Example:**<br>
`$tHTML->showHead();`



