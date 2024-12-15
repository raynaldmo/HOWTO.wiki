   * [PHP](#php)  
   * [Links](#links)  
   * [Command Line Usage](#command-line-usage)  
   * [PHP Tags](#php-tags)  
      * [Short tags](#short-tags)  
   * [Variable, Class and Function Names](#variable-class-and-function-names)  
   * [Data Types](#data-types)  
      * [Boolean Type](#boolean-type)  
      * [Integer Type](#integer-type)  
      * [Float/Double Type](#floatdouble-type)  
      * [String Type](#string-type)  
         * [Single quoted string](#single-quoted-string)  
         * [Double quoted string](#double-quoted-string)  
         * [Heredoc](#heredoc)  
         * [Nowdoc](#nowdoc)  
         * [Variable parsing](#variable-parsing)  
         * [Accessing characters in strings](#accessing-characters-in-strings)  
         * [Comparing Strings](#comparing-strings)  
         * [Common String Functions](#common-string-functions)  
      * [Array Type](#array-type)  
         * [Indexed Array](#indexed-array)  
         * [Associative Array](#associative-array)  
         * [Printing array contents](#printing-array-contents)  
         * [Creating Arrays](#creating-arrays)  
         * [Multi-dimensional arrays](#multi-dimensional-arrays)  
         * [Array Iteration](#array-iteration)  
         * [Array copy by value](#array-copy-by-value)  
         * [Array copy by reference](#array-copy-by-reference)  
         * [Delete element from array](#delete-element-from-array)  
         * [Convert array to list of variables](#convert-array-to-list-of-variables)  
         * [Convert between array and string](#convert-between-array-and-string)  
         * [Commonly used array functions](#commonly-used-array-functions)  
         * [Adding and removing array elements](#adding-and-removing-array-elements)  
         * [Other Array functions](#other-array-functions)  
         * [Sorting Arrays](#sorting-arrays)  
      * [Object Type](#object-type)  
         * [Creating objects](#creating-objects)  
         * [Printing object contents](#printing-object-contents)  
         * [Object iteration](#object-iteration)  
         * [Object copy](#object-copy)  
      * [Resource Type](#resource-type)  
      * [Null Type](#null-type)  
      * [Callable Type](#callable-type)  
   * [Converting Between Data Types](#converting-between-data-types)  
      * [Convert to boolean](#convert-to-boolean)  
      * [Convert to integer](#convert-to-integer)  
      * [Convert boolean to integer](#convert-boolean-to-integer)  
      * [Convert float to integer](#convert-float-to-integer)  
      * [Convert string to integer](#convert-string-to-integer)  
      * [Convert to float](#convert-to-float)  
      * [Convert boolean to float](#convert-boolean-to-float)  
      * [Convert integer to float](#convert-integer-to-float)  
      * [Convert string to float](#convert-string-to-float)  
      * [Convert to string](#convert-to-string)  
      * [Convert boolean to string](#convert-boolean-to-string)  
      * [Convert integer or float to string](#convert-integer-or-float-to-string)  
      * [Convert array to string](#convert-array-to-string)  
      * [Convert object to string](#convert-object-to-string)  
      * [Convert null to string](#convert-null-to-string)  
      * [Convert to array](#convert-to-array)  
      * [Convert object to array](#convert-object-to-array)  
      * [Convert to object](#convert-to-object)  
      * [Convert array to object](#convert-array-to-object)  
      * [Convert other types (array, object, resource) to float](#convert-other-types-array-object-resource-to-float)  
      * [Convert other types (array, object, resource) to integer](#convert-other-types-array-object-resource-to-integer)  
   * [Type Conversion](#type-conversion)  
      * [Arithmetic Operators  , -, *, /, \x, **](#arithmetic-operators-------)  
      * [Comparison Operators ==, === !=, !== &lt;&gt;, &lt;, &gt;, &lt;=, &gt;=](#comparison-operators---------)  
      * [Logical Operators &amp;&amp;, ||, and, or, xor, !](#logical-operators---and-or-xor-)  
      * [String Operators ., .=](#string-operators--)  
      * [Bitwise Operators &amp;, |, ^, ~, &lt;&lt;, &gt;&gt;](#bitwise-operators------)  
      * [Array Operators  , ==, ===, !=, !==, &lt;&gt;](#array-operators------)  
      * [Shorthand Comparison Operators](#shorthand-comparison-operators)  
   * [Variable State](#variable-state)  
      * [Examples with scalars](#examples-with-scalars)  
      * [Examples with arrays](#examples-with-arrays)  
      * [Examples with objects](#examples-with-objects)  
      * [Empty variables](#empty-variables)  
   * [Variable References](#variable-references)  
   * [Variable Variables](#variable-variables)  
   * [Predefined Variables](#predefined-variables)  
      * [Superglobals](#superglobals)  
   * [Constants](#constants)  
   * [Functions](#functions)  
      * [Defining a function](#defining-a-function)  
      * [Calling a function](#calling-a-function)  
      * [Default parameters](#default-parameters)  
      * [Variable Scope](#variable-scope)  
      * [Variable Parameters](#variable-parameters)  
      * [Return Values](#return-values)  
      * [Static Variables](#static-variables)  
      * [Variable Functions](#variable-functions)  
   * [Language Constructs](#language-constructs)  
   * [PHP Regular Expressions](#php-regular-expressions)  
   * [PHP OOP](#php-oop)  
      * [OOP Benefits](#oop-benefits)  
      * [OOP Terms](#oop-terms)  
      * [Classes and Objects](#classes-and-objects)  
         * [Properties/Attributes](#propertiesattributes)  
         * [Constants](#constants-1)  
         * [Scope Resolution Operator ::](#scope-resolution-operator-)  
         * [Methods](#methods)  
         * [Method Chaining](#method-chaining)  
         * [Constructor](#constructor)  
         * [Destructor](#destructor)  
         * [Static Methods and Properties](#static-methods-and-properties)  
         * [Class Property and Method Scope Summary](#class-property-and-method-scope-summary)  
         * [Type Hinting](#type-hinting)  
         * [Magic Methods](#magic-methods)  
         * [Overloading](#overloading)  
         * [Object Cloning](#object-cloning)  
         * [Introspection](#introspection)  
         * [Object Serialization](#object-serialization)  
      * [Inheritance](#inheritance)  
         * [Constructors](#constructors)  
      * [Abstract Classes](#abstract-classes)  
      * [Interfaces](#interfaces)  
      * [Abstract Class vs Interface differences](#abstract-class-vs-interface-differences)  
      * [Traits](#traits)  
      * [Polymorphism](#polymorphism)  
      * [Late Static Binding](#late-static-binding)  
      * [Namespaces](#namespaces)  
   * [Exception Handling](#exception-handling)  
   * [Dependency Injection](#dependency-injection)  
   * [OOP Design Patterns](#oop-design-patterns)  
   * [PHP 7](#php-7)  
      * [Scalar Type Hinting](#scalar-type-hinting)  
         * [Scalar Return Type Declaration](#scalar-return-type-declaration)  
         * [Weakly type-checked return values](#weakly-type-checked-return-values)  
         * [Strictly type-checked return values](#strictly-type-checked-return-values)  
         * [Scalar Parameter Declaration](#scalar-parameter-declaration)  
         * [Weakly type-checked parameters](#weakly-type-checked-parameters)  
         * [Strictly type-checked parameters](#strictly-type-checked-parameters)  
         * [Scalar Type Hints Summary](#scalar-type-hints-summary)  
      * [Compound Type Return Declaration](#compound-type-return-declaration)  
         * [Nullable Types](#nullable-types)  
      * [Error Handling](#error-handling)  
      * [Throwable Interface](#throwable-interface)  
   * [Error Reporting](#error-reporting)  
   * [Logging](#logging)  
   * [Preserving State](#preserving-state)  
      * [Form Hidden Fields](#form-hidden-fields)  
      * [Query Strings](#query-strings)  
      * [Cookies](#cookies)  
      * [Sessions](#sessions)  
   * [Security](#security)  
      * [Data Validation](#data-validation)  
      * [Cross-Site Scripting (XSS)](#cross-site-scripting-xss)  
      * [SQL Injection](#sql-injection)  
      * [Cross-site Request Forgery (CSRF)](#cross-site-request-forgery-csrf)  
   * [Time &amp; Date](#time--date)  
   * [File System](#file-system)  
   * [Database](#database)  
   * [Forms](#forms)  
   * [Packagist and Composer](#packagist-and-composer)  
   * [Autoloading](#autoloading)  

# PHP
* PHP (recursive acronym for PHP: Hypertext Preprocessor) is a widely-used open  
source general-purpose scripting language that is especially suited for web  
development and can be embedded into HTML

# Links
* [PHP The Right Way](http://www.phptherightway.com/)  
* [DesignPatternsPHP](http://designpatternsphp.readthedocs.io/en/latest/README.html) 

# Installation on MacOS
```
$ brew install php
...
// At the end of install, the following error may pop up
Error: The `brew link` step did not complete successfully
The formula built, but is not symlinked into /usr/local
Could not symlink sbin/php-fpm
/usr/local/sbin is not writable.

// Fix error by executing the below commands
$ sudo mkdir /usr/local/sbin
$ sudo chown -R $(whoami) $(brew --prefix)/sbin
$ brew link php
....

$ which php
/usr/local/bin/php

$ php -v
PHP 8.2.12 (cli) (built: Nov  6 2023 02:54:37) (NTS)
Copyright (c) The PHP Group
Zend Engine v4.2.12, Copyright (c) Zend Technologies
    with Zend OPcache v8.2.12, Copyright (c), by Zend Technologies
```
## Enable PHP in Apache
```
To enable PHP in Apache add the following to httpd.conf and restart Apache:
    LoadModule php_module /usr/local/opt/php/lib/httpd/modules/libphp.so

    <FilesMatch \.php$>
        SetHandler application/x-httpd-php
    </FilesMatch>

Finally, check DirectoryIndex includes index.php
    DirectoryIndex index.php index.html

The php.ini and php-fpm.ini file can be found in:
    /usr/local/etc/php/8.2/

To start php now and restart at login:
  brew services start php
Or, if you don't want/need a background service you can just run:
  /usr/local/opt/php/sbin/php-fpm --nodaemonize

```

# Command Line Usage
* [Using PHP from the command line](https://www.php.net/manual/en/features.commandline.php)

# PHP Tags
* When PHP parses a file, it looks for opening and closing tags, which are :  
```<?php and ?>```  
* These tags tell PHP to start and stop interpreting the code between them.

## Short tags
```<? echo 'this code is within short tags'; ?>```
* Code within these tags ```<?= 'some text' ?>``` is a shortcut for this code:  
```<? echo 'some text' ?>```

# Variable, Class and Function Names
* In PHP function, keywords and class names are _**case insensitive**_
* Variable names are _**case sensitive**_ and
  * must start with ```$``` sign
  * can only contain letters, numbers and underscore

# Data Types
* PHP implements 8 data types
* Four scalar types
```
1. boolean       // true or false value
2. integer       // whole number
3. float/double  // decimal number
4. string        // sequence of characters
```
* Two compound types
```
5. array         // map of names or numbers to values
6. object        // contains properties and methods
```
* Two special types
```
7. resource      // reference to an external resource
8. null          // can only contain null as a value,
                 // means variable doesn't contain a value
```
* Use ```is_xxx()``` functions to check type  
```is_int($x), is_float($f), is_array($arr), is_null($var) etc.```

* Use ```gettype()``` to return a variable's type
```
$var;
echo gettype($var);      // "NULL"
$var = 100;
echo gettype($var);      // "integer"
```
* Use ```settype()``` to set variable to a particular type  
```
$var = 8.23
settype($var, 'string');  // changes type, returns true or false
$newvar = (string)$var;   // cast to string but $var type remains unaffected
```
* For _**security (when processing user input for example),**_ use explicit casting  
or ```settype()``` when data of a certain type is required

## Boolean Type
* Use constants ```true or false``` (case insensitive)
```
$status = true;
```
## Integer Type
* PHP doesn't support ```unsigned integer```
* Integer is a number in set  ```{..., -2, -1, 0, 1, 2,... }```
* Number can be specified in decimal, hex, octal or binary  

```$x = 1234, $x = 0123, $x = 0x1A, $x = 0b111```

* Size of integer is platform dependent
  * Use ```PHP_INT_SIZE``` and ```PHP_INT_MAX``` 
    constants to determine size in bytes and max size
* Integer overflow and division resulting in fractions are converted to float
```
var_dump(25/7); // float(3.57142)
```
## Float/Double Type
```
$f = 1.234;
$f = 1.2e3;
$f = 7E-10;
```
* Size of float is platform dependent but most likely follows 64 bit IEEE/IEEE 754 format
* Use ```is_nan()``` function fo determine if a number is a valid floating point value
* Don't compare floating point numbers directly for equality  
  * Use BC math functions ```bccomp(), bcadd() etc.``` to compare and perform operations  
    on float values

## String Type
* A string is a series of characters, where a character is the same as a byte
* This means PHP only supports a 256 byte character set and hence does not 
  offer _**native**_ Unicode support
* Compare to JavaScript where ```String``` type is 16-bit Unicode character
* There is no byte type in PHP, string type fills this role
* String literal can be specified in four different ways
  * Single quoted
  * Double quoted
  * Heredoc syntax
  * Nowdoc syntax

### Single quoted string 
```
echo 'This is a simple string';
echo 'You can also have embedded newlines  
in single quoted strings';

// Escape single quote (\')
echo 'I\'ll be back';             // I'll be back

// Escape backslash  (\\)
echo 'go to dir C:\\';           // go to dir C:\

// No other escape sequences are recognized when using single quotes
echo 'This is not a newline\n';  // This is not a newline\n
```
* _**Variable interpolation/parsing**_ is NOT performed when using single quotes
```
$x = 100;
$fruit = 'apple';
echo 'I have $x {$fruit}s';  // I have $x {$fruit}s

// Compare with using double quoted string
echo "I have $x ${fruit}s";  // I have 100 apples
```

### Double quoted string
* If a string is double quoted, the following escape character sequences are recognized:
```
\n, \r, \t, \r, \f
\\
\$
\"
\0 through \777    (character octal value)
\x0 through \xff  (character hex value)
```
*  Double quoted strings allow for _**variable parsing**_
```
// Ex1
print "The sauce cost \$\061\060.\x32\x35.";  // The sauce cost $10.25.

// Ex2
$juices = array("apple", "orange", "koolaid" => 'purple');
echo "I like {$juices['koolaid']}  juice";    // I like purple juice

// Ex3
class Shape {
  public $width;
}
$square = new Shape();
$square->width = 1;

// This square is 100 centimeters wide
echo "This square is {$square->width}00 centimeters wide"  

// Ex4
echo "Hello $person->name";
```

### Heredoc
* Use for long strings with multiple single or double quotes and/or lots of  
variables. Quotes don't have to be escaped.
* Variable parsing/interpolation is done inside a Heredoc
```
// Example
$cnt = 2;
$str = <<< EOD
Example of "string" spanning $cnt lines
using heredoc syntax.
EOD;
$echo $str; // Example of "string" spanning 2 lines using heredoc syntax
```

### Nowdoc
* Nowdocs are to single-quoted strings what Heredocs are to double-quoted  
strings. 
* No variable parsing/interpolation is done inside Nowdoc
```
// Example
$str = <<< 'EOD'
Example string of two lines - line 1
line 2
EOD;
```
### Variable parsing
* Variables in double quoted strings and Heredocs are evaluated/parsed
```
// Ex1 - simple variables
$juice = 'orange';
echo "I like $juice juice" . PHP_EOL; // I like orange juice

// Ex2 - arrays
$colors = ['yelllow', 'red', 'green', 'favorite' => 'blue'];
echo "The first color is $colors[0]";               // yellow

// Use curly braces {} when using quoted array keys
// Either below syntax works
echo "My favorite color is ${colors['favorite']}";  // blue
echo "My favorite color is {$colors['favorite']}";  // blue

// Ex3 - arrays
$arr = array();
$arr['key'] = [0, "one", "two", "three"];
echo "Value is {$arr['key'][2]}"; // two

// Ex4 - objects
class Person {
  public $name = '';
}
$person = new Person();
$person->name = 'Raynald';
echo "Hello person->name";  // Hello Raynald

```
### Accessing characters in strings
```
$str = 'This is a string';
echo $str[0]       // T
echo $str{0}       // T
```
* Strings can be modified after they're created
```
// Ex1
$str = 'This is a string';
echo $str;         // This is a string
$str[0] = 't';
echo $str;         // this is a string

// Ex2
$str = 'abcd';
echo $str;         // 'abcd'
$str[strlen($str) - 2] = 'z';
echo $str;         // 'abzd'
```
* Use ```ord()``` function to get ASCII code of string character
```
$str = 'abcd';
echo ord($str);    // 97
echo ord($str[1])  // 98
```

* Each character is string type
```
echo gettype($str[1])  // string
```
### Whitespace characters
```
" " (ASCII 32 (0x20)), an ordinary space.
"\t" (ASCII 9 (0x09)), a tab.
"\n" (ASCII 10 (0x0A)), a new line (line feed).
"\r" (ASCII 13 (0x0D)), a carriage return.
"\0" (ASCII 0 (0x00)), the NUL-byte.
"\x0B" (ASCII 11 (0x0B)), a vertical tab.
```

### Comparing Strings
* ```==``` converts operands to numbers
```
echo (3 == '3' ? 'yes' : 'no');  // yes
```
* ```===``` does not convert operands and is strict comparison
```
echo (3 === '3' ? 'yes' : 'no');  // no
```
* ```>, <, >=, <=``` when used in comparison when one operand is a number,
other operand is converted to number
```
echo (3 < '4' ? 'yes' : 'no');   // yes
echo (3 > '4' ? 'yes' : 'no');   // no
```
* Use ```strcmp()``` and ```strcasecmp()``` to explicitly compare two strings as strings

### Common String Functions
```
// convert string to array
explode()             
// Ex1
$str = 'this is a string'
$arr = explode(" ", $str);
var_dump($arr);
array(4) {
  [0]=>
  string(4) "this"
  [1]=>
  string(2) "is"
  [2]=>
  string(1) "a"
  [3]=>
  string(6) "string"
}

// Ex2
$data = "test:*:1023:1000::/home/test:/bin/sh";
list($user, $pass, $uid, $gid, $gecos, $home, $shell) = explode(":", $data);
echo $user;   // "test"
echo $pass;   // "*"
echo $gecos;  // ""
echo $home;   // "/home/test"
echo $shell;  // "/bin/sh"

// Convert array into string
implode()
// Ex
$array = array('lastname', 'email', 'phone');
$comma_separated = implode(": ", $array);
echo $comma_separated; // "lastname: email: phone"

// find length of string
strlen()

// access individual string characters           
$char = $str[index] 

// return part of string
substr()
// Ex
$username = substr($_GET['username'],0,8);

// compare two strings
strcmp() 
```
* String search functions
```
// find first occurrence of a string
strstr()

// find position of first occurrence of substring in string      
strpos()        
// Ex
if (strpos($_POST['email'], '@') === false) {
    print 'There was no @ in the e-mail address!';
}

strrpos()       // same as strpos() but finds last location
strpbrk()       // search s string for any set of characters
substr_count()  // count the number of substring occurrences
preg_match()    // perform a regular expression match
```
* Replacing text in strings
```
str_replace()     // replace search string with replacement string
substr_replace()  // replace specified portion of target string
strtr()           // replace certain characters in target string w/ other chars
```
* Formatting strings
```
printf()        // output a formatted string
sprintf()       // return a formatted string
trim()          // Strip whitespace (or other characters) from the beginning and end of a string
ltrim()         // Strip whitespace (or other characters) from the beginning of a string
rtrim()         // Strip whitespace (or other characters) from the end of a string
str_pad()       // Pad a string to a certain length with another string
wordwrap()      // Wraps a string to a given number of characters
number_format() // Format a number with grouped thousands
nl2br()         // Inserts HTML line breaks before all newlines in a string
```

## Array Type
* Two types of arrays
  * Indexed  
    * Elements are referenced by ```numeric index```
  * Associative 
    * Elements are referenced by strings - ```$key - $value pair```

### Indexed Array
```
// Ex1
$states = array('Alabama', 'Alaska', 'California', 49 => 'Wisconsin', Wyoming);
$states = ['Alabama', 'Alaska', 'California', 49 => 'Wisconsin', Wyoming];
echo count($states);    // 4
echo $states[2];        // 'California'
echo $states[49];       // 'Wisconsin'
echo $states[50];       // 'Wyoming'
echo $states[3];        // undefined offset
```

### Associative Array
* Can be used as a hash table, map, set or dictionary
```
// Ex2
// Associative arrays - use 'key' => 'value' syntax
$state = array('AL' => 'Alabama', 'AK' => 'Alaska', 'CA' => 'California');
$state = ['AL' => 'Alabama', 'AK' => 'Alaska', 'CA' => 'California'];
echo $state['CA']; // 'California'
```
### Printing array contents
* Use ```var_dump()``` or  ```print_r()```
```
var_dump($state);
array(3) {
  'AL' =>
  string(7) "Alabama"
  'AK' =>
  string(6) "Alaska"
  'CA' =>
  string(10) "California"
}

print_r($state);
Array
(
    [AL] => Alabama
    [AK] => Alaska
    [CA] => California
)
```

### Creating Arrays
* A second method of creating arrays is by means of the array operator ```[]```
```
// Ex1
$arr[] = 10;      // no need to do $arr = array() or $arr = [] first
$arr[] = 11;      // dynamically add another element
$arr['three'] = 3;

echo count($arr);  // 3

var_dump($arr);
array(3) {
  [0] =>
  int(10)
  [1] =>
  int(11)
  'three' =>
  int(3)
}

// Ex2
// Curly braces {} can also be used to access array elements

echo $arr{0};   // 10
```

### Multi-dimensional arrays
```
// Ex1 
// using array() syntax
$nba = array(
  array('city' => 'Golden State', 'team' => 'Warriors'),
  array('city' => 'Portland', 'team' => 'Trailblazers'),
  'team' => array('city' => 'Chicago', 'team' => 'Bulls')
);

// using [] array syntax
$nba = [
  ['city' => 'Golden State', 'team' => 'Warriors'],
  ['city' => 'Portland', 'team' => 'Trailblazers'],
  'team' => ['city' => 'Chicago', 'team' => 'Bulls']
];

var_dump($nba);
array(3) {
  [0] =>
  array(2) {
    'city' =>
    string(12) "Golden State"
    'team' =>
    string(8) "Warriors"
  }
  [1] =>
  array(2) {
    'city' =>
    string(8) "Portland"
    'team' =>
    string(12) "Trailblazers"
  }
  'team' =>
  array(2) {
    'city' =>
    string(7) "Chicago"
    'team' =>
    string(5) "Bulls"
  }
}

echo $nba[0]['city']; // 'Golden State'
echo $nba[0]['team']; // 'Warriors'
echo $nba[1]['city']; // 'Portland'
echo $nba[1]['team']; // 'Trailblazers'

echo $nba['team']['city']; // 'Chicago'
echo $nba['team']['team']; // 'Bulls'
```
```
// Ex2
$arr1 = [
  'foo' => 'bar', 42 => 24,'multi' => ['dimensional' => ['array' => 'foo'] ]
];

echo ($arr1['foo']);                             // 'bar'
echo ($arr1['multi']['dimensional']['array']);   // "foo"

var_dump($arr1['multi']);
array(1) {
  'dimensional' =>
  array(1) {
    'array' =>
    string(3) "foo"
  }
}

// dynamically add an element
$arr1['multi'][] = 3.14;

var_dump($arr1['multi']);
array(2) {
  'dimensional' =>
  array(1) {
    'array' =>
    string(3) "foo"
  }
  [0] =>
  double(3.14)
}
```

### Array Iteration
```
// Ex1
$states = array('AL' => 'Alabama', 'AZ' => 'Arizona', 'CA' => 'California');
foreach($arr as $state) {
  echo $state . PHP_EOL;
}

// output
Alabama
Arizona
California

// Ex2
foreach ($arr as $key => $state) {
  echo "$key, $state" . PHP_EOL;
}

// output
AL, Alabama
AZ, Arizona
CA, California

// Ex3
// Use reference operator if need to modify array value inside of 
// foreach() loop
$arr = array(1, 2, 3, 4);
foreach ($arr as $key => &$value) {   // note use of reference operator
    $value *= 2;
}
var_dump($arr);
array(4) {
  [0] =>
  int(2)
  [1] =>
  int(4)
  [2] =>
  int(6)
  [3] =>
  int(8)

unset($value); // break the reference with the last element

// Ex5
// Use while loop to iterate array
while ( $el = each($arr) ) {
  echo "key: $el[0], value: $el[1]\n";
}

// output:
key: AL, value: Alabama
key: AZ, value: Arizona
key: CA, value: California

// Ex6
// Use for loop to iterate array
$names = ['Ray', 'Bill', 'Jermaine', 'Tyrone'];

for ($i = 0; $i < count($names); $i++) {
  echo "$names[$i]\n"
}

// output:
Ray
Bill
Jermaine
Tyrone
```

### Array copy by value
* Arrays by default are copied by value
* Use reference operator ```&``` to copy array by reference
```
// Ex1
$arr1 = [2, 'array' => ['one', 'two', 'three'] ];

// Copy by value
$arr2 = $arr1;

var_dump($arr1);
array(2) {
  [0] =>
  int(2)
  'array' =>
  array(3) {
    [0] =>
    string(3) "one"
    [1] =>
    string(3) "two"
    [2] =>
    string(5) "three"
  }
}

var_dump($arr2);
array(2) {
  [0] =>
  int(2)
  'array' =>
  array(3) {
    [0] =>
    string(3) "one"
    [1] =>
    string(3) "two"
    [2] =>
    string(5) "three"
  }
}

// Add new element to $arr2
$arr2['array'][] = 'four';

// $arr1 is unaffected
var_dump($arr1);
array(2) {
  [0] =>
  int(2)
  'array' =>
  array(3) {
    [0] =>
    string(3) "one"
    [1] =>
    string(3) "two"
    [2] =>
    string(5) "three"
  }
}

```
### Array copy by reference
* Use reference operator ```&``` to copy array by reference
```
// Ex1
$arr1 = [2, 'array' => ['one', 'two', 'three'] ];

// Copy by reference
// $arr3 and $arr1 are aliases of each other
$arr3 = &$arr1;

var_dump($arr1);
array(2) {
  [0] =>
  int(2)
  'array' =>
  array(3) {
    [0] =>
    string(3) "one"
    [1] =>
    string(3) "two"
    [2] =>
    string(5) "three"
  }
}

var_dump($arr3);
array(2) {
  [0] =>
  int(2)
  'array' =>
  array(3) {
    [0] =>
    string(3) "one"
    [1] =>
    string(3) "two"
    [2] =>
    string(5) "three"
  }
}

// Add new element to $arr3
$arr3['array'][] = 'four';

// element is also added to $arr1
var_dump($arr1);
array(2) {
  [0] =>
  int(2)
  'array' =>
  array(4) {
    [0] =>
    string(3) "one"
    [1] =>
    string(3) "two"
    [2] =>
    string(5) "three"
    [3] =>
    string(4) "four"   <===== element added
  }
}
```

### Delete element from array
* Use ```unset()``` function
```
// Ex1
$arr = array('a' => NULL, 'b' => 2);
unset($arr['b']);

var_dump(in_array(2, $arr));
bool(false)

var_dump($arr);
array(1) {
  'a' =>
  NULL
}

```

### Convert array to list of variables 
* Use ```list()``` construct
```
// Ex1
$book = array('Black Genius', 'Dick Russell');
list($title, $author) = $book;
echo $title;   // 'Black Genius'
echo $author;  // 'Dick Russell'
```

### Convert between array and string
* Use ```explode()/split()``` and ```implode()/join()``` functions
```
// Ex1
$fruit = 'apple pear orange';

// convert string to array - single element array
$arr = (array)$fruit;

var_dump($arr);
array(1) {
  [0] =>
  string(17) "apple pear orange"

// convert string to array - multi element array
$arr1 = explode(' ', $fruit);

var_dump($arr1);
array(3) {
  [0] =>
  string(5) "apple"
  [1] =>
  string(4) "pear"
  [2] =>
  string(6) "orange"
}

// Ex2
// Convert array to string
$fruit = [ 'apple' 'pear', 'orange' ];
$str = implode(' ', $fruit);
echo $str;      // 'apple pear orange'
```

### Commonly used array functions
* ```count()``` return count of elements in array
```
// Ex1
$arr[0]  = 7;
$arr[5]  = 9;
$arr[10] = 11;
echo count($arr);    // 3
```
* ```in_array()``` check if value exists in an array
```
// Ex1
$fruit = array('apple', 'grapes', 'cherries');
in_array('cherries', $fruit);   // true
```
* ```list()``` assign variables from array
```
// Ex1
$info = array('Ray', 'test@example', 'active');

list($name, $email, $status) = $info;
echo "$name $email $status" // 'Ray test@example.com active'
```
* ```each()``` return the current key and value pair from an array
  * advanced array 'cursor' with each call
* _**NOTE:**_ This function has been DEPRECATED as of PHP 7.2.0
```
// Ex1
$book = [ 'title' => 'Black Genius', 'author' => 'Dick Russell', 
          'published' => 1993 
        ];

// get first array element
$el = each($book);
echo $el[0];        // title
echo $el[1];        // Black Genius
echo $el['key'];    // title
echo $el['value'];  // Black Genius

// get second array element
$el = each($book);
echo $el[0];        // author
echo $el[1];        // Dick Russell
echo $el['key'];    // author
echo $el['value'];  // Dick Russell

// Ex2
// Use each() function in while loop
$book = [ 'title' => 'Black Genius', 'author' => 'Dick Russell', 
          'published' => 1993 
        ];

while (list($key, $value) = each($book)) {
   echo "$key : $value\n";
}

// output
title: Black Genius
author: Dick Russell
published: 1993

// Ex3
// recommended way of looping through array
foreach($book as $key => $val) {
  echo "$key: $val\n";
}

// output
title: Black Genius
author: Dick Russell
published: 1993
```
* ```range()``` create an array containing a range of elements

### Adding and removing array elements
```
array_slice()    // extract a slice of an array
array_push()     // add one or more elements to end of array
array_unshift()  // add one or more elements to beginning of array
array_pop()      // remove element at end of array
array_shift()    // remove element at beginning of array
```

### Other Array functions
* ```array_key_exists()```  check if key (or index) exists in array
```
// Ex
$arr = array('first' => 1, 'second' => 2);
array_key_exists('first', $arr));  // true
```
* ```array_keys()```  return keys of an array
```
// Ex1
$arr = array(0 => 100, 'color' => 'red');
print_r(array_keys($arr));

Array
(
    [0] => 0
    [1] => color
)
```
* ```array_values()``` re-index arrays
```
// Ex1
$arr = ('k1' => 'apple', 'k2' => 'orange', 'k3' => 'cherries');
$arr = array_values($arr);  // 0 => 'apple', 1 => 'orange', 2 => 'cherries'
```
* ```array_reverse``` returns an array with elements in reverse order
```
// Ex1
$arr = array('x' => 'a', 10 => 'b', 'c');

var_dump(array_reverse($arr));
array(3) {
  [0]=>
  string(1) "c"
  [1]=>
  string(1) "b"
  ["x"]=>
  string(1) "a"
}
```
* ```array_flip()```  exchanges all keys with their associated values in an array
```
// Ex1
$input = array("oranges", "apples", "pears");
$flipped = array_flip($input);

print_r($flipped);
Array
(
    [oranges] => 0
    [apples] => 1
    [pears] => 2
)
```
* ```array_walk()```  apply a user supplied function to every member of an array
* ```array_diff()```  computes the difference of arrays
* ```array_merge()``` merge one or more arrays
* ```array_combine()``` create an array by using one array for keys and another for its values
```
// Ex1
$keys = array('one', 'two', 'three');
$values = array(1, 2, 3);
$arr = array_combine($keys, $values);

var_dump($arr);
array(3) {
  ["one"]=>
  int(1)
  ["two"]=>
  int(2)
  ["three"]=>
  int(3)
}
```

### Sorting Arrays
* ```sort()```   sort indexed array in ascending order
* ```rsort()```  sort indexed array in descending order
* ```asort()```  sort associative array ascending order
* ```arsort()``` sort associative array descending
* ```ksort()```  sort associative array by key ascending
* ```krsort()``` sort associative array by key descending
* ```array_multisort()``` sort multiple arrays at once

## Object Type 
* See [Classes and Objects](https://www.php.net/manual/en/language.oop5.php)

### Creating objects

### Printing object contents

### Object iteration

### Object copy 
* Objects are always copied and passed by reference - compare to Arrays which by default are passed by value
```
// Ex 1
class A {
    public $val = 1;
}  

$a = new A();
$b = $a;     // $a and $b are aliases
$b->foo = 2;
echo $a->foo ;  // 2

// Ex 2
$c = new A();
$d = &$c;    // $c and $d are aliase
$d->foo = 2;
echo $c->foo;  // 2

// Ex 3
$e = new A();
function f1($obj) {
  $obj->val = 2;
}
echo $e->val;  // 1

f1($e);
echo $e->val;  // 2
```

## Resource Type
* A resource type variable is a special variable holding a reference to an external resource - such as a database
```
// Ex1
TBD
```

## Null Type 
* ```NULL (or null)```  value represents a variable with no value
* NULL is the only possible value of type null
* A variable is considered to be null if
  * it's assigned the constant NULL or null ```$val = NULL```
  * it hasn't yet been set to a value
  * it's been unset
* Use ```isset()``` instead of ```is_null()``` to check if a variable has been set

## Callable Type
* Callable type is basically a callback function
```
// Ex1
// Example callback function
function cb() {
  echo "Hello world!\n";
}

call_user_func('cb');
```

# Converting Between Data Types
## Convert to boolean
* Using cast
```
$x = 100;
$x_b = (bool)$x;    // 'boolean' keyword can also be used
echo gettype($x_b); // 'boolean';
```
* Cast is most times un-necessary since a _**value is automatically converted**_  
if an operator, function or control structure requires a boolean argument

* Using ```settype()```
```
$x = 100;
settype($x, 'bool');
echo $x;          // 1
echo gettype($x); // 'boolean'
```
* When a value of different type is converted to boolean the following are considered ```FALSE```  
```
boolean FALSE
integer 0
float 0.0
empty string ""
array with zero elements
object with zero members
```
* All other values are considered TRUE, including any resource value

## Convert to integer
* Implicitly convert using cast - similar to ```Number()``` in JavaScript
```
$x = (integer)1.0;  // (int)1.0 also works
```
* or use ```intval()``` - similar to ```parseInt()``` in JavaScript
```
intval(4.2);             // 4
intval('42');            // 42
intval(('+42');          // 42
intval ('10 banana');    // 10
intval ('banana');       // 0
(int)'10 banana';        // 10
(int)'banana 10';        // 0
```
## Convert boolean to integer
```
// TRUE becomes 1, FALSE becomes 0
$status = true;
echo intval($status); // 1
```

## Convert float to integer
```
// floating point number is rounded down
$f = 3.14;
echo (int)$f; // 3
```

## Convert string to integer 
* similar to C ```strtod()``` function

* If string contain characters '.', 'e', or 'E' and numeric value fits into integer 
limit (PHP_INT_MAX), string is evaluated as float.  Otherwise string is evaluated as float
```
$x = 1 + "10.5";         // float (11.5)
$x = 1 + 'robin10';      // integer (1)
$x = 1 + '10robin';      // integer (11)
$x = 1.0 + "100 apples"; // float(101.0)
```

## Convert to float
* Implicitly convert using cast
```
$f = (float)100;
echo $f;          // 100;
echo gettype($f); // double
```
* Use ```floatval()``` function
```
$f = floatval("3.14");
echo $f;          // 3.14
echo gettype($f); // double
```

## Convert boolean to float
```
// TRUE becomes 1, FALSE becomes 0
$status = true;
$f = (float)$status;
echo $f;             // 1
echo gettype($f);    // double
$status = false;
$f = (float)$status;
echo $f;             // 0 
```
## Convert integer to float
* Use cast or ```floatval()```

## Convert string to float
* Use same rule for converting string to integer

## Convert to string
* Implicitly convert using cast
```
$val = 100;
$str = (string)$val;  // Compare with JavaScript String() constructor
```
* Use ```strval()``` function
```
$f = 10.569;
$s = strval($f);
echo $s;          // 10.69
echo gettype($s); // string
```
* In an expression, if string type is needed, string conversion is  
automatically done. This is what happens when using ```echo``` and ```print```  constructs
```
$x = 100;
echo 'This is ' . $x; // This is 100
```

## Convert boolean to string
```
// TRUE becomes '1', FALSE becomes "" (empty string)
```
## Convert integer or float to string
```
// Converts to string representation
$x = 100;
$str = (string)$x; // '100'
```
## Convert array to string
```
// Array gets converted to string 'Array' and generates
// PHP Notice
$arr = [];
$s = 'This is a string';
$x = 100;
echo "$arr $s $x";  // Array This is a string 100
PHP Notice:  Array to string conversion 
```
## Convert object to string
```
// Generates fatal error
// Ex1
class Test1 { };
$obj = new Test1();
echo (string)$obj;
PHP Catchable fatal error:  Object of class Test1 could not be converted to string

// Ex2
$obj1 = new stdClass;
$obj1->name = 'Raymond';
print_r($obj1);
stdClass Object
(
    [name] => Raymond
)
echo (string)$obj1;
PHP Catchable fatal error:  Object of class stdClass could not be converted to string
```
## Convert null to string
```
// Null gets converted to empty string ""
```
## Convert to array
* For integer, float, string, boolean and resource types converting to array  
  results in an array with a single element
* Converting NULL type to an array results in an empty array
* Implicit conversion using cast
```
// Ex1
$x = 100;
$f = 3.14;
$s = 'This is a string';
$status = true;
$n = null;

$arr = [ (array)$x, (array)$f, (array)$s, (array)$status, (array)$n ];

var_dump($arr);
array(5) {
  [0] =>
  array(1) {
    [0] =>
    int(100)
  }
  [1] =>
  array(1) {
    [0] =>
    double(3.14)
  }
  [2] =>
  array(1) {
    [0] =>
    string(16) "This is a string"
  }
  [3] =>
  array(1) {
    [0] =>
    bool(true)
  }
  [4] =>
  array(0) {
  }
}
```

## Convert object to array
* Object is converted to associative array or empty array
```
// Ex1
$obj = new stdClass();
$arr = (array)$obj;

// Empty array
var_dump($arr);
array(0) {
}

// Ex2
$obj1 = new stdClass();
$obj1->name = 'Ray';
$arr1 = (array)$obj1;

// Associative array
var_dump($arr1);
array(1) {
  'name' =>
  string(3) "Ray"
}
```
## Convert to object

## Convert array to object

## Convert other types (array, object, resource) to float
* Converting from these types to float is undefined (or may evaluate to 0 or 1)

## Convert other types (array, object, resource) to integer
* Converting from these types to integer is undefined (or may evaluate to 0 or 1)
* Converting from any type to resource type is undefined
* Use ```is_resource()``` to check if variable is resource type
* Use ```get_resource_type()``` to determine what type of resource

# Type Conversion
* When an operator or a statement expects a value of a certain type  
but a different type is given, PHP does automatic type conversion

## Arithmetic Operators ```+, -, *, /, %, **```
* Allowed operand types are ```integer```, ```float```, ```string```, ```boolean``` , ```null```
* For other types, ```array```, ```object``` etc., result is undefined and will most 
likely throw an exception
* In general operands are, if necessary, converted to either an integer
or a float and the result is an integer or a float
  * boolean true gets converted to 1 or 1.0
  * boolean false gets converted to 0 or 0.0
  * string gets parsed to integer or float or 0 if not parsable
  * null gets converted to 0 or 0.0
* If both operands are integers, no conversion is necessary and result
is an integer
* If both operands are floats, no conversion is necessary and result
is a float
* If either operand is a float/double, both operands are converted to 
float and result is float
```
// Ex1
// integer converted to float
$f = 3.14;
$x = 100;
$res = $x + $f;

var_dump($res);
double(103.14)

// Ex2
// string converted to float
$f = 3.14;
$s1 = '100 string';  // will be parsed to 100.0
$res = $s1 + $f;

var_dump($res);
double(103.14)

// Ex3
// string converted to float
$f = 3.14;
$s2 = 'this is a string'; // will be parsed to 0.0
$res = $s2 + $f;

var_dump($res);
double(3.14)
```
* If both operands are strings, string is converted to integer or float
and the result is integer or float
* String will be converted to 0 if it can't be parsed as a number
```
// Ex1
// string converted to float
$s1 = "1.2e3";;
$s2 = "1.0e2";
var_dump($s1 + $s2);
double(1300)

// Ex2
// string converted to integer
$s1 = '1200 string';
$s2 = '100';
var_dump($s1 + $s2);
int(1300)
```
* If one operand is string and other is integer, string is converted to 
integer and result is integer
* String will be converted to 0 if it can't be parsed as a number

## Comparison Operators ```==, === !=, !== <>, <, >, <=, >=```
* In general same type conversion behavior applies as with **Arithmetic operators**
* Above behavior also applies when using switch statement
* Type conversion is _**not**_ performed for ```===, !==``` operators
* If comparison is between number and string, string is converted to number
and comparison is performed numerically. If string can't be parsed to number,
it's set to 0

## Logical Operators ```&&, ||, and, or, xor, !```
* Both operands are converted to boolean
* Operation always returns boolean value
* ```&& or ||``` operators can't be used to set a value

```
// Ex 1
$x = 100;
$y = 1000;
$f = 3.14;
$s1 = 'string';
$s2 = ''; // empty string
$n = null;

var_dump($x && $y);
bool(true)

var_dump($x && $f);
bool(true)

var_dump($f && $s1);
bool(true)

var_dump($f && $s2);
bool(false)

var_dump($s1 || $s2);
bool(true)

// Ex 2
// can't use || operator to set a value
// compare with JavaScript, which would set $res to 'avocado'
$res = 0 || 'avocado';

var_dump($res);
bool(true)

// use ternary operator for JavaScript effect
$res = null               // $res never set to a value or unset
$res = $res ? 0 : 'avocado';

var_dump($res);
string(7) "avocado"
```

## String Operators ```., .=``` 
* Perform string concatenation
* _**Operands are treated as strings**_
```
// Ex1
echo 1 . 2;      // 12
echo 1 + 2;      // 3
echo '1.0 ' . 1  // 1.01
```

## Bitwise Operators ```&, |, ^, ~, <<, >>```
* For ```&, | and ^```, if both operands are strings, then ASCII value of characters
that make up string will be used and result is string. Otherwise both operands are 
converted to integers and result is integer

## Array Operators ```+, ==, ===, !=, !==, <>```
* ```+``` operator means union
```
// Ex1
$arr1 = array('k1' => 1, 'k2' => 2);
$arr2 = ['k3' => 3];
var_dump($arr1 + $arr2);
array(3) {
  'k1' =>
  int(1)
  'k2' =>
  int(2)
  'k3' =>
  int(3)
}
```
* See PHP Manual for more examples

## Shorthand Comparison Operators
* [Shorthand Comparison Operators](https://stitcher.io/blog/shorthand-comparisons-in-php)
* Shorthand ternary operator (```?:```) - Used to shorten if/else structures
```
// Ex 1
$initial = false   // or null or 0 or ""
$result = $initial ?: 'default';
echo $result;  // 'default'

$initial = 'some string'
$result = $initial ?: 'default';
echo $result;  // 'some string'

// compare with long version
$result = $initial ? $initial : 'default';
```
* Null coalescing operator (```??```)
* Introduced in PHP 7
* Used to provide default values _instead of null_
```
// Ex 1
$result = $undefined ?? 'fallback'; 
echo $result;  // 'fallback'

$unassigned;
$result = $unassigned ?? 'fallback'; 
echo $result; // 'fallback'

$assigned = 'foo';
$assigned ?? 'fallback'; // 'foo'

'' ?? 'fallback'; // ''
'foo' ?? 'fallback'; // 'foo'
'0' ?? 'fallback'; // '0'
0 ?? 'fallback'; // 0
false ?? 'fallback'; // false
```
* Spaceship operator
  * Introduced in PHP 7
  * Used to compare two values (integer, string, array or object)
  * 0 will be returned when both operands are equals
  * 1 when the left operand is larger
  * -1 when the right operand is larger
```
// Ex 1
// integer comparison
1 <=> 2;  // -1

// string comparison
'a' <=> 'z'; // -1

// array comparison
[[1, 2], [2, 2]] <=> [[1, 2], [1, 2]]; // 1

// object comparison
$dateA = DateTime::createFromFormat('Y-m-d', '2000-02-01');
$dateB = DateTime::createFromFormat('Y-m-d', '2000-01-01');
$dateA <=> $dateB; // 1
```

# Variable State
* [The Definitive Guide To PHP's isset And empty](http://kunststube.net/isset/)
* A variable is either _**set or unset**_
* A variable _**with any value assigned to it**_, true or false, empty or nonempty, is set
* The language construct ```isset()``` returns true when passed a variable that’s set
* To turn a variable that’s set into one that’s unset, call ```unset()``` on the variable
or assign NULL to the variable
* Scalars, arrays, and objects can all be passed to ```unset()```
* You can also pass ```unset()``` multiple variables to unset them all

## Examples with scalars
```
// Ex1
$var = ''; // empty string

// evaluates to TRUE so the text will be printed
if (isset($var)) {
    echo "This var is set so I will print.";
}

// Ex2
$a = "test";
$b = "anothertest";

var_dump(isset($a));      // TRUE
var_dump(isset($a, $b));  // TRUE

unset ($a);

var_dump(isset($a));     // FALSE
var_dump(isset($a, $b)); // FALSE

// Ex3
$foo = NULL;
var_dump(isset($foo));   // FALSE
```

## Examples with arrays
```
// Ex1
$a = array ('test' => 1, 'hello' => NULL, 'pie' => array('a' => 'apple'));

var_dump(isset($a['test']));            // TRUE
var_dump(isset($a['foo']));             // FALSE
var_dump(isset($a['hello']));           // FALSE

// user array_key_exists() to check for a valid key
var_dump(array_key_exists('hello', $a)); // TRUE

// checking deeper array values
var_dump(isset($a['pie']['a']));        // TRUE
var_dump(isset($a['pie']['b']));        // FALSE
var_dump(isset($a['cake']['a']['b']));  // FALSE
```

## Examples with objects
```
// Ex1
$obj = new stdClass();

// object has no methods or properties but is still considered set
var_dump(isset($obj));
bool(true)
```

## Empty variables
* A variable is considered _**empty**_ if it does not exist or if its value 
equals FALSE
* Use language construct ```empty()``` to determine if a value is empty
* ```empty()``` does not generate a warning if the variable does not exist.
* The following things are considered to be empty
  * ```""  an empty string```
  * ```0   0 as an integer```
  * ```0.0 0 as a float```
  * ```"0" 0 as a string```
  * ```NULL```
  * ```FALSE```
  * ```array() empty array```
  * ```$no_value; variable declared, but without a value```

```
// Ex1
// the following variables are empty but are set since they all have values
$x = 0;
$s = "";
$arr = [];

var_dump(empty($x)); // same result for $s, $arr
bool(true)

var_dump(isset($x, $s, $arr));
bool(true)

// objects are not empty even without any properties or methods
$obj = new stdClass();
class Test { }
$obj1 = new Test();

var_dump(empty($obj));
bool(false)

var_dump(empty($obj1));
bool(false)

// variable never set to a value
// variable is both empty and not set
$no_value;

// empty() won't issue a warning
var_dump(empty($no_value));
bool(true)

// isset() won't issue a warning
var_dump(isset($no_value));
bool(false)
```

# Variable References
* Use ```&``` operator to get _**reference**_ to a variable
```
// Ex1
$x = &$x1;
$x = 100;

var_dump($x, $x1);
int(100)
int(100)

// Ex2
$my_var = 123;
$my_ref = &$my_var;  // $my_ref is an alias of $my_var;
$my_var++;

var_dump($my_var, $my_ref);
int(124)
int(124)

$my_ref++;

var_dump($my_var, $my_ref);
int(125)
int(125)
```

# Variable Variables
* A variable variable takes the _**value**_ of a variable and treats that as the
name of a variable.
* Use ```$$``` notation to reference the value of a variable whose name is stored 
in another variable
```
// Ex1
$food = 'fruit';
$$food = 'apple'; // Turn 'fruit' into a variable, and set it to 'apple'

var_dump($fruit);
string(5) "apple"
```


# Predefined Variables
* PHP provides several predefined/built-in variables
```
Superglobals — built-in variables that are always available in all scopes
$GLOBALS — References all variables available in global scope
$_SERVER — Server and execution environment information
$_GET — HTTP GET variables
$_POST — HTTP POST variables
$_FILES — HTTP File Upload variables
$_REQUEST — HTTP Request variables
$_SESSION — Session variables
$_ENV — Environment variables
$_COOKIE — HTTP Cookies
$php_errormsg — The previous error message
$HTTP_RAW_POST_DATA — Raw POST data
$http_response_header — HTTP response headers
$argc — The number of arguments passed to script
$argv — Array of arguments passed to script
```

## Superglobals
* Several predefined variables _**Superglobals**_ 
* Superglobals are available in all scopes throughout a PHP script or
  application
* They don't require ```global $variable``` to access them within functions or methods
```
// list of Superglobals
$GLOBALS
$_SERVER
$_GET
$_POST
$_FILES
$_COOKIE
$_SESSION
$_REQUEST
$_ENV
```

# Constants
* Use ```define()``` function
```
// define ('NAME', value);
// Ex1
define("DB_NAME", "posts");
define("DB_USER", "test");
define("DB_HOST", "localhost");

// Ex2
define ('USERNAME', 'raynaldmo');
```
* Constants cannot be put within quotation marks to print
```
// Ex1
echo "Username is USERNAME";              // this won't work
echo "Username is " . USERNAME . PHP_EOL; // this works (string concatenation)
```
* Like _**Superglobals**_, the scope of a constant is global
* A constant can be accessed anywhere without regard to scope

# Functions
## Defining a function
```
function [&] function_name(param1 [,param2]) {
  // statements
}
```
## Calling a function
```
$value = function_name([param, ...])
```
* Function Parameters
* Pass by value
```
$x = 100;
function f($x) {
  echo "\$x is $x";
  $x = 200
}
f($x);  // $x is 100

var_dump($x);
int(100)
```

* Pass by reference  - use ```&``` operator
* Use to modify variable value inside a function
```
// Ex1
function doubler(&$val) {
  // val value is modified inside function
  $val <<= 1;
}

$x = 4;
doubler($x);
echo "\$x is $x";  // $x is 8
```

```
// Ex2
function wrap_in_html_tag(&$text, $tag = 'strong') {
    $text = "<$tag>$text</$tag>";
}

$text = 'I am a man';
echo $text;                // 'I am a man'
wrap_in_html_tag($text);
echo $text;                // '<strong>I am a man</strong>';
```

```
// Ex3
// Arrays like scalars are passed by value - use ```&``` operator to pass by reference
function update(array $arr) {
 $arr[0] = 1;
 $arr[] = 'four';
}

function update2(array &$arr) {
 $arr[0] = 1;
 $arr[] = 'four';
}

$arr = ['one', 2, 3];

var_dump($arr);
array(3) {
  [0] =>
  string(3) "one"
  [1] =>
  int(2)
  [2] =>
  int(3)
}

update($arr);

var_dump($arr);
array(3) {
  [0] =>
  string(3) "one"
  [1] =>
  int(2)
  [2] =>
  int(3)
}

update2($arr);

var_dump($arr);
array(4) {
  [0] =>
  int(1)
  [1] =>
  int(2)
  [2] =>
  int(3)
  [3] =>
  string(4) "four"
}
```

## Default parameters
```
// Ex1
function f($default_param = true) {
  // statements
}

// Ex2
function f1($p1, $p2 = array(1,2,3) ) {
  // params with default values must be right-most
}
```

## Variable Scope
* Any variable used inside a function is by default _**limited to local function scope**_
```
// Ex1
$a = 3;      // $a in global scope
function f() {
  $a +=2;    // this $a is not the same $a in global scope
}

f();         // "Notice:  Undefined variable: a"
echo $a;     // 3

// to make global variable visible inside function, use global keyword
// Ex2
$a = 3;      // $a in global scope
function f() {
  global $a;  // or $GLOBALS['a'] += 2;
  $a +=2;
}

f();
echo $a;     // 5

// Ex 3
// global variable must be manipulated directly
// setting global variable to a local variable won't work
$a = 3;
function f1() {
  $b = global $a;
  $b += 2;   // copy global to local variable
}

f1();
echo $a;  // 3
```

## Variable Parameters
* Use functions ```func_get_args(), func_num_args(), func_get_arg()``` to process functions
that have a variable amount of parameters
```
// Ex1
function f2() {
  $arr = func_get_args();
  $count = func_num_args();
  $val = func_get_arg(arg_number);
  // do processing
}
```

## Return Values
* Use an ```array()``` to return multiple values from a function
```
// Ex1
function f() {
  return [ 'pizza', 'turkey', 'ham' ];
}

$food = f();
foreach ($food as $item) {
  echo "food is $item\n";
}

'pizza'
'turkey'
'ham'
```

* Return a value by reference - use ```&``` operator
```
// Ex1 
function &f(&$s) {
  $s = 'This is a string';
  return $s;
}

$res = &f($s);
var_dump($res);
string(16) "This is a string"

// Ex2
// note $haystack array is passed by reference
// and function returns a reference
function &array_find_value($needle, &$haystack) {
    foreach ($haystack as $key => $value) {
        if ($needle == $value) {
            return $haystack[$key];  <=== return value by reference
        }
    }
}

$minnesota = array('Bob Dylan', 'F. Scott Fitzgerald',
                   'Prince', 'Charles Schultz');

// $prince is a reference to the third element in $minnesota array
// note & pre-pended to function call
$prince = &array_find_value('Prince', $minnesota);

// modify array element that matched 'Prince'
$prince = 'O(+>';

print_r($minnesota);
Array
(
    [0] => Bob Dylan
    [1] => F. Scott Fitzgerald
    [2] => O(+>     <=== modified array element
    [3] => Charles Schultz
)
```

## Static Variables
* Use ```static``` keyword to implement a static variable inside a function
```
// Ex1
function nextNumber() {
  static $counter = 0;
  return ++$counter;
}
echo nextNumber(); // 1
echo nextNumber(); // 2

var_dump($counter);
NULL
```

## Variable Functions
* Store function name in a string
```
// Ex1
$trig_functions = array('sin', 'cos', 'tan');
$degrees = 45;
foreach ($trig_functions as $f) {
  echo "$f($degrees) = " . $f(deg2rand($degrees)). '\n';
}
// sin(45) = 0.707, cos(45) = 0.707, tan(45) = 1
```

# Language Constructs
* The following are PHP _**language constructs**_ and not functions
  * ```die(), exit()```
  * ```echo(), print()```
  * ```return()```
  * ```empty(), isset(), unset()```
  * ```eval()```
  * ```include(), include_once(), require(), require_once()```
  * ```list()```
  * Parentheses are not necessarily required when using
  * Check with PHP manual as they may not completely behave like normal functions

# PHP Regular Expressions
* [ RegEX cheatsheet](https://quickref.me/regex.html)

# PHP OOP
## OOP Benefits
* Re-usability
  * Incorporating methods and data into self-contained classes lends itself to code
    re-use
* Extensible
  * Base classes can be extended to provide additional functionality
* Maintenance
  * Debugging and maintenance is easier since all code/data is encapsulated in a class

## OOP Terms
* Class
  * A class is a _**template**_ for objects
* Object
  * Instance of a class
* Property/Attribute
  * A variable declared in class
  * Scope can be ```public```, ```private```, ```protected```, ```static```
* Method
  * Function declared inside class
  * Scope can be ```public```, ```private```, ```final```, ```static```, ```abstract```
* Encapsulation
  * Wrapping up of data and functions that operate on that data inside a class
* Inheritance
  * _**Inheritance**_ is the ability to use one class definition (parent class) as the basis of
    another class definition (child class)
  * Child class inherits properties and methods from base class and can over-ride them
  * Child class can add new functionality in addition to functionality in base class
  * Use ```extends``` keyword to extend a class
```
// Ex1
class ParentClass {
  // ....
}

class ChildClass extends ParentClass {
  // ...
}
```
* Access Control - _**Scope or Visibility**_
  * Controls the accessibility of class members (_attributes and methods_)
    outside the class and in subclasses of class (public, private, protected)
  * Access control keywords are ```public```, ```private```, ```protected```
* Polymorphism
  * Polymorphism is the _**ability of parent and child classes to define methods with the same name**_
  * _**Method execution is based on the class definition of the method**_
* Design Patterns
  * Recipes for solving common design problems

## Classes and Objects
* Defining a class
```
// Ex1
class Person {
  public $name = '';

  function getName() {
    return $this->name;
  }

  function setName($name) {
    $this->name = $name;
  }
}
```
* Creating an object
```
// Ex1
$person  = new Person();
$person->setName("Ray");
$name = $person->getName();
echo $name; // "Ray"
```

### Properties/Attributes
* PHP supports four class property scopes ```public```, ```private```, ```protected```, ```static```
  * Also called _**Access Modifiers**_
*  **Note:** ```final``` scope is not supported for properties or constants

### ```public``` scope
```
// Ex1
class Employee {
  public $name;  // accessible outside of class
}

$emp = new Employee();
$emp->name = "Buffy";  // ok to access outside of class
```

### ```private``` scope
```
// Ex1
class Employee {
  private $name;  // NOT accessible outside of class
}

$emp = new Employee();
$emp->name = "Bugs Bunny";  // error
```

### ```protected``` scope
```
// property is accessible within parent class and child class but not outside of class
// Ex1
class Employee {
  protected $wage;

  public function setWage($wage) {
    $this->wage= $wage;
  }

  public function getWage() {
    return $this->wage;
  }
}

class Manager extends Employee {

}

$emp = new Employee();
$emp->wage = 10000;       // error

$mgr = new Manager();
$mgr->wage = 20000;      // error

$emp->setWage(10000);
echo $emp->getWage(). PHP_EOL;  // 10000

$mgr->setWage(20000);
echo $mgr->getWage(). PHP_EOL;  // 20000
```

### ```static``` scope
```
// static properties are class level variables
// this means they can be accesses without instantiating an object
// Ex1
class Employee {
  public static $company = 'ACME';  
}

// access static variables via scope resolution operator (::)
echo Employee::$company;  // 'ACME'
```

### ```$this``` keyword
* ```$this``` is a reference to the calling object
* _Used within a class method to refer to the calling object_  
```
// Ex 1
class Employee {
  private $ein;

  public function setEin($ein) {
    $this->ein = $ein;   // $this represents calling object ($emp)
  }
  
  public function getEin() {
   return $this->ein;
  }
}

$emp = new Employee();
$emp->setEin('123-45-6789');   // $emp == $this
echo $emp->getEin();           // '123-45-6789'
```

### Constants
* Use ```const``` keyword
```
// Ex1
class mathFunctions {
  const PI = '3.14159265';
}

echo mathFunctions::PI; // '3.14159265';
```
* PHP 7.1 added support for _**Private Constants**_
```
// Ex2
class mathFunctions {
  private const PI = '3.14159265';
  public getPI() {
    return self::PI;
  }
}

echo mathFunctions::PI;               <=== this generates an error
echo (new MathFunction())->getPI();   <=== this works
```

### Scope Resolution Operator ```::```
* Use scope resolution operator to:
  * Access static properties and constants
  * Access static properties within a class method - use with ```self``` keyword
  * Allow access to overridden class properties or methods
  * Access class members through class as opposed through instances of the class (objects)
  * Get the fully qualified name of a class
```
// Ex1 - Access static properties and constants
class Class1 {
  public static $ein = 743578;
  const COMPANY_NAME = 'ACME';
}

echo Class1::$ein;        // 743578
echo Class1::COMPANY_NAME; // 'ACME'
```

```
// Ex2 - Access static properties within a class method
// self keyword is to classes as $this is to objects
class Visitors {
  private static $visitors = 'I am a visitor';

  public static function getVisitors() {
    return self::$visitors; // cannot use $this since $visitors is static
  }
}

echo Visitors::getVisitors();  // 'I am a visitor'
```

```
// Ex3 - Access parent method
class ParentClass {
  function __construct() {
    echo 'Using parent constructor' . PHP_EOL;
  }
}

class SubClass extends ParentClass {
  function __construct() {
    parent::__construct();  // access over-ridden parent constructor
    echo 'using SubClass constructor' . PHP_EOL;
  }
}
```

```
// Ex4 - Access class members through class
class Class1 {
  public static staticProperty = true;
  // ....
}

echo Class1::staticProperty;  // 1
```
```
// Ex5 - Get the fully qualified name of class ClassName
namespace Name\Space;
class ClassName {}

echo ClassName::class;  // Name\Space\ClassName
```

### Methods
* PHP supports six method scopes 
* ```public```, ```private```, ```protected```, ```final```, ```static```, ```abstract```

### ```public``` scope
* Method can be used in class or outside of class (via object)
```
// Ex1
class Visitors {
  public function greetVisitor() {
    //
  }

  function sayGoodbye() {  // default scope is public
    //
  }
}

$v = new Visitors();
$v->sayGoodbye();

// only valid if no $this reference inside greetVisitor()
Visitors::greetVisitor(); 
```

### ```private``` scope
* Method can only be used within originating class
* Method cannot be called by object instance or child class
```
// Ex1
class Employee {
  private function adjustWage() {
    echo "adjustWage()\n";
  }

  public function calculateWage() {
    $this->adjustWage();
    echo "calculateWage()\n";
  }
}

class Manager extends Employee {

}

$emp = new Employee();
$emp->calculateWage(); 
$emp->adjustWage();     // error

$mgr = new Manager();
$mgr->calculateWage(); 
$mgr->adjustWage();     // error
```

### ```protected``` scope
* Method can only be called _**within**_ originating class and child classes
```
class Employee {
  protected $ein;

  function __construct($ein) {
    if ($this->verifyEIN($ein) {
      $this->ein = $ein;
    }
  }

  protected function verifyEIN($ein) {
    return true;
  }
}

class Manager extends Employee {
   public function checkMgrEIN($ein) {
     return verifyEIN($ein)
}

$emp = new Employee(123);
$emp->verifyEIN(123);  // Fatal error: Cannot access protected function

$mgr = new Manager(123);
$mgr->verifyEIN(123);  // Fatal error: Cannot access protected function
```

### ```static``` scope
* Method is shared by all class instances
* _Inside of class, static properties and methods are referred to using ```self``` keyword_
```
// Ex1
class Visitor {
  private static $visitors = 'visitors';

  private static function getVisitors() {
    return self::$visitors;   // use 'self' instead of $this
  }
}

echo Visitor:getVisitors(); // 'visitors'
```

### ```final``` scope
* Prevents class method from being overridden by a child class
```
// Ex1
class Employee {
  // final keyword prevents child class from over-ridding getName() method
  final public function getName() {
    //
  }
}

class Manager extends Employee {
  public function getName() {
    //
  }
}

$emp = new Employee();
$emp->getName();       // ok

$mgr = new Manager();
$mgr->getName();       // error - cannot over-ride getName() method
```

### ```abstract``` scope
* Declared only within a parent class but implemented in child class
* Used to define an API that is to be implemented
```
// Ex1
abstract class Employee {
  // Define APIs for child classes to implement
  abstract function hire();
  abstract function promote();
}

// Contractor class implements hire() and promote() methods
class Contractor extends Employee {
  function hire() {
    // ...
  }

  function promote() {
    // ...
  }
}
```

### Method Chaining
* When class methods return ```$this``` (the calling object), the methods
can be chained together
```
// Ex1
class Employee {
  private $name;
  private $position;

  public function setName($name) {
    $this->name = $name;
    return $this;
  }

  public function setPosition($position) {
    $this->position = $position;
    return $this;
  }
}

$emp = new Employee();

// look ma, method chaining!
$emp->setName('Bugs Bunny')->setPosition('Actor');

var_dump($emp);
object(Employee)#1 (2) {
  ["name":"Employee":private]=>
  string(10) "Bugs Bunny"
  ["position":"Employee":private]=>
  string(5) "Actor"
}
```

### Constructor
* Method that automatically executes at time of object instantiation
* Use keyword  ```__construct``` to specify method is a constructor
```
// Ex1
class Employee {
  private $ein;

  public function __construct($ein) {
    $this->ein = $ein;
  }

  public function getEIN() {
    return $this->ein;
  }
}

$emp = new Employee('123-45-6789');
echo $emp->getEIN()    // '123-45-6789'
```

### Destructor
* Method that automatically executes when object is destroyed or unset
* Use keyword  ```__destruct``` to specify method is a destructor
* Most of the time a destructor method is not required since PHP will
automatically destroy any objects in memory when script finishes executing
* May need though to define custom destructor method in certain cases
```
// Ex1
class Employee {
  private $ein;

  function __destruct() {
    //
  }
}

$emp = new Employee();
unset($emp);  // __destruct() is called
```
### Static Methods and Properties
* Static methods and properties are _**class wide**_
* Can be accessed without the need to create an object
* Useful and typically used for implementing
  * Counters
  * Utility methods
```
// Ex1
// Counter example
class Utils {
   // static property
   public static $count = 0;

   // static method
   public static function updateCnt($val) {
     self::$count += $val;
     return self::$count;
   }

   // Ok for non-static method to access static property
   public test function showCount() {
     return self::$count;
   }
}

echo Utils::$count;        // 0
echo Utils::updateCnt(1)   // 1
echo Utils::updateCnt(2)   // 3
echo Utils::updateCnt(-1)  // 2

$util = new Utils();
echo $util->showCount() . PHP_EOL;  // 2
```

```
// Ex2
// Utils example
class Utils {
  // use header function to redirect user
  public static function redirect($url) {
    header("Location: $url");
    exit; }
  }
}

Utils::redirect('http://www.phpenthusiast.com');
```
### Class Property and Method Scope Summary
```
class Employee {
	public $class = __CLASS__;
	private $name;
	private $ein;
	protected $salary;
	protected $position;

	public function __construct($name, $ein, $salary, $position ) {
	    echo get_class() . ' >> constructor' . PHP_EOL;
	    $this->name = $name;
	    $this->ein  = $ein;
	    $this->salary = $salary;
	    $this->position = $position;
	}

	public function getName() {
		return $this->name;
	}

	public function getEin() {
		return $this->ein;
	}

	public function getSalary() {
		return $this->salary;
	}

	public function getPosition() {
		return $this->position;
	}

	private function privateMethod() {
		echo get_class() . ' >> private method' . PHP_EOL;
	}

	public function testPrivateMethod() {
		$this->privateMethod();
	}

	protected function protectedMethod() {
		echo get_class() . ' >> protected method' . PHP_EOL;
	}

	public function testProtectedMethod() {
		$this->protectedMethod();
	}

	final function finalMethod() {
		echo get_class() . ' >> final method' . PHP_EOL;
	}

}

class Manager extends Employee {
	public function __construct($name, $ein, $salary, $position) {
		parent::__construct($name, $ein, $salary, $position);
		echo get_class() . ' >> constructor' . PHP_EOL;
	}

	protected function protectedMethod() {
		echo get_class() . ' >> protected method' . PHP_EOL;
	}

	// This will cause error: Cannot override final method Employee::finalMethod()
	// public function finalMethod() {
	//	echo get_class() . ' >> final method' . PHP_EOL;
	// }

	public function testProtectedMethod() {
		$this->protectedMethod();
	}

	public function testPrivateMethod() {
		$this->privateMethod();
	}

        // Fatal error: Cannot override final method Employee::finalMethod()
	// final function finalMethod() {
	// 	echo get_class() . ' >> final method' . PHP_EOL;
	// }

	public function testFinalMethod() {
		// $this->finalMethod();
	}
}

// Exercise Employee class methods
$emp = new Employee( 'Simon', 1234, 25000, 'Accountant' );  // Employee >> constructor
echo $emp->getName() . PHP_EOL; // Simon
echo $emp->getEin() . PHP_EOL;  // 1
echo $emp->getSalary() . PHP_EOL;  // 25000
echo $emp->getPosition() . PHP_EOL;  // Accountant

echo "$emp->class\n"; // Employee

// Fatal error: Uncaught Error: Cannot access private property Employee::$name
// echo $emp->name;

// Fatal error: Uncaught Error: Cannot access protected property Employee::$salary
// echo $emp->salary;

// Fatal error: Uncaught Error: Call to protected method Employee::protectedMethod()
// $emp->protectedMethod();

$emp->testProtectedMethod(); // Employee >> protected method

// Fatal error: Uncaught Error: Call to private method Employee::privateMethod()
// $emp->privateMethod();

$emp->testPrivateMethod(); // Employee >> private method

$emp->finalMethod();       // Employee >> final method

// Exercise Manager  class methods
$mgr = new Manager( 'Ray', 1, 1000000, 'CEO' ); // Employee >> constructor Manager  >> constructor
echo $mgr->getName() . PHP_EOL;   // Ray
echo $mgr->getEin() . PHP_EOL;    // 1
echo $mgr->getSalary() . PHP_EOL;  // 1000000
echo $mgr->getPosition() . PHP_EOL;  // CEO

echo $mgr->class; // Employee - Note it's not Manager !

// Notice: Undefined property: Manager::$name
// echo $mgr->name;

// Fatal error: Uncaught Error: Cannot access protected property Manager::$salary
// echo $mgr->salary;

// Fatal error: Uncaught Error: Call to protected method Manager::protectedMethod()
// $mgr->protectedMethod();

$mgr->testProtectedMethod(); // Manager >> protected method

// Fatal error: Uncaught Error: Call to private method
// $mgr->privateMethod();

// Fatal error: Uncaught Error: Call to private method Employee::privateMethod() from context 'Manager'
// $mgr->testPrivateMethod();

$mgr->finalMethod();       // Employee >> final method

```
### Type Hinting
* Type hinting is used in methods or standalone functions to indicate the  
  data type of method/function parameters
* Useful for detecting type mis-matches leading to potential errors
* PHP5 and PHP7 support type hinting for ```array``` and ```object``` types
* PHP7 adds type hinting for scalars -  ```boolean```, ```integer```, ```float```, ```string```
```
// Ex1
// array type in a function
// note array keyword preceeding argument $arg
function f(array $arg) {
    // ...
}

f('string');      // generates fatal error
f([ 1, 2, 3 ]);   // ok

// Ex2
// class/object type
class MyClass {
  public $str = 'Hello World';
}

function f1(MyClass $foo) {
  echo $foo->str;
}

$obj = new MyClass();
f1($obj); // ok

$str = 'MyClass';
f1($str); // fatal error
```

### Magic Methods
* Special class methods (with PHP reserved names) that implement specific
functionality

* ```__construct(), __destruct()```

* ```__get(), __set(), __isset(), __unset()```

* ```__call() __callStatic()```

* ```__toString(), __clone(), __invoke(), __set_state()```

* ```__sleep(), __wakeup()```

* ```__debugInfo()```

### Overloading
* Overloading refers to the _**ability to dynamically create class properties and methods**_
  * Does not work with static properties/attributes

* ```__get()``` - invoked when an undefined or inaccessible property is accessed  

* ```__set()``` - invoked when a value is assigned to an undefined or inaccessible property  

* ```__isset()``` - invoked when ```isset() or empty()``` is called on an undefined or  
inaccessible property  

* ```__unset()``` - invoked when ```unset()``` is called on undefined or inaccessible property  

* ```__call()``` - invoked when an undefined or inaccessible non-static method is called

* ```__callStatic()``` Same as __call but applies to static method
```
// Ex1
class Person {
    // list name and email as valid properties
    protected $data = array('name' => '', 'email' => '');

    // allows access to internal data (i.e. $obj->name) without separate
    // individual getXXX() routines
    public function __get($property) {
        if (isset($this->data[$property])) {
            return $this->data[$property];
        } else {
            return null;
        }
    }

    // enforce the restriction of only setting
    // pre-defined properties
    public function __set($property, $value) {
        if (isset($this->data[$property])) {
            $this->data[$property] = $value;
        }
    }

    public function __isset($property) {
        return isset($this->data[$property]);
    }

    public function __unset($property) {
        if (isset($this->data[$property])) {
            unset($this->data[$property]);
        }
    }
}
```

### Object Cloning
* Use ```clone``` function
```
// Ex1
$destobj = clone $srcObj;

// Define __clone method in class to add custom code after clone is called

class Employee {
  // ...
  function __clone() {
    // custom code called after clone
  }
}
```

### Introspection
* Introspection is the ability of a program to examine object  
  characteristics (name, class, parent class, properties, methods)

* Check if object belongs to a class
```
// Ex1
class ParentClass
{
}

class MyClass extends ParentClass
{
}

$a = new MyClass;

var_dump($a instanceof MyClass);      // true
var_dump($a instanceof ParentClass);  // true
```
* Get class name as a string
```
// use ::class notation
// Ex1
namespace Test\Introspection;
class ParentClass {
}

class MyClass extends ParentClass {
}

echo \Test\Introspection\ParentClass::class . PHP_EOL;
'Test\Introspection\ParentClass'

echo \Test\Introspection\MyClass::class . PHP_EOL;
'Test\Introspection\MyClass'
```
* Examine classes

```boolean class_exists(className)```  
```array get_declared_classes()```  
```array get_class_methods($className)```  
```array get_class_vars($className)```  

* Examine objects

```boolean is_object($obj)```  
```string get_class($obj)```  
```boolean method_exists($obj, method)```  
```array get_object_vars($obj)```  
```string get_parent_class($className)```  

### Object Serialization
* Serialization converts an object to a string to be stored in a file or  
database

* Serialize object
```
$s = serialize($obj);
file_put_contents('file.txt', $s);
```

* Un-serialize object
```
$s = file_get_contents('file.txt');
$obj = unserialize($s);
```

## Inheritance
* _**Inheritance**_ is the ability to use one class definition (parent class) as the basis of
    another class definition (child class)
```
// Ex1
class Employee {
  ...
}

class Manager extends Employee {
 ...
}

class Executive extends Manager {
 ...
}
```

### Constructors
* If parent class defines constructor, it executes when child class is
  instantiated unless child class has defined its own constructor
```
// Ex1
class Employee {
  protected $name;
  
  // not executed when Manager object is instantiated
  public function __construct($name) {  
    $this->name = __CLASS__  . ' '. $name;
    echo __CLASS__ . ' constructor' . PHP_EOL;
  }
  
  public function getName() {
    return $this->name;
  }
}

class Manager extends Employee {

  // overrides parent constructor
  public function __construct($name) { 
    $this->name = __CLASS__  . ' '. $name;
    echo __CLASS__ . ' constructor' . PHP_EOL;
  }
}

$emp = new Employee('employee');  // 'Employee constructor'
echo $emp->getName() . PHP_EOL;   // 'Employee employee'

$mgr = new Manager('manager');    // 'Manager constructor'
echo $mgr->getName() . PHP_EOL;   // 'Manager manager'
```

* To force parent constructor to be called, use ```parent``` keyword  
with scope resolution operator ```::```
```
// Ex2
class Executive extends Manager {
  public function __construct($name) {
    parent::__construct($name);
  }
}

$exec = new Executive('executive'); // 'Manager constructor'
echo $exec->getName() . PHP_EOL;    // 'Manager executive''
```

* Calling constructor using class name also works
```
// Ex3
class Executive extends Manager {
  function __construct($name) {
    Employee::__construct($name);
    Manager::__construct($name);
    ...
  }
}
```

## Abstract Classes
* An ```abstract``` class is _**template**_ version of a parent class
* Serves as a parent (base) class to be inherited
* Used to implement an API for child classes that have a ```'is a'```  
  relationship to the parent abstract class
* Abstract classes _**cannot be instantiated**_
* Abstract classes are meant to be extended by child class(es)
* Abstract methods are defined in abstract class - using ```abstract``` keyword  
  and must be implemented by any child class
* Abstract classes can implement non-abstract methods and attributes
```
// Ex1
// parent abstract class
abstract class Database {
  protected $attr = 'database_class';

  // abstract methods
  abstract protected function connect($arr);
  abstract protected function query($str);
  
  // non-abstract method
  protected function method3($var) {

  }
}

// child class that extends abstract parent class
class MySQL extends Database {
  protected $dbc;
  protected $query;

  // Implement abstract method
  public function connect($arr) {
    // do something with $arr
  }

  // Implement abstract method
  public function query($str) {
    // do something with $str
  }
}
```

## Interfaces
* An Interface defines a _**specification for implementing some functionality**_
* Classes that implement Interfaces don't necessarily have an ```'is a'```    
  relationship to the Interface
* An Interface cannot be instantiated
* All Interface methods must be public
* An Interface cannot have properties/attributes
* A class can implement multiple interfaces
* Note that a class _**cannot**_ inherit from multiple parents
* Use the ```implements``` keyword to implement an interface
```
// Ex1
interface Crud {
  public function create($data);
  public function read();
  public function update($data);
  public function delete();
}

class User implements Crud {
  // implement all interface methods for user management

}

class Posts implements Crud {
  // implement all interface methods for blog post management
}

// Ex2 - Implement multiple interfaces
interface Printable {
  public function printOutput();
}

interface Scannable {
  public function ScanInput();
}

// Implement multiple interfaces
class Image implements Printable, Scannable {
  public function printOutput() {
    // custom printing algorithm for images
  }

  public function scanInput() {
    // custom scanning algorithm for images
  }
}

// Implement multiple interfaces
class Document implements Printable, Scannable {
  public function printOutput() {
    // custom printing algorithm for documents
  }

  public function scanInput() {
    // custom scanning algorithm for documents
  }
}
```

## Abstract Class vs Interface differences
* **Code**
  * Interfaces can have:
    * abstract methods, constants
    * no need to use ```abstract``` keyword for methods
  * Abstract Classes can have:
    * abstract methods, constants, concrete methods, properties
* **Access Modifiers**
  * Interfaces support:
    * public
  * Abstract Classes support:
    * public, private, protected
* **Number of Parents**
  * Interfaces
    * A child class can implement multiple interfaces
  * Abstract Classes
    * A child class can only inherit from one abstract class

## Traits
* In PHP a child class can only inherit from a single parent class  
  * At times though we would like to use functionality from multiple classes
  * One way to do this is to _chain_ classes
  * An alternative way is to use Traits
* Traits allow you add functionality to a class without using inheritance
  * Supported in PHP 5.4+
  * Using a Trait in a class is pretty much equivalent to doing a  
    ```require()``` or ```include()``` inside the class
* Multiple traits can be used by a class
* Traits cannot be instantiated
* Traits can have abstract methods, properties and constants
* Logging or debug functions are common usage for Traits
* Use ```trait``` keyword to label a class as a Trait
* Use ```use``` keyword to use a Trait in a class
```
// Ex1
trait Logger {
  public function log($message) {
    echo "$message\n";
  }
}

class Class1 {
  use Logger;    // Use Trait in class
  // ......
  function __construct($str) {
    $this->log($str);
  }
}

$class1 = new Class1('I am Class1');
$class1->log("Look ma, I'm using a Trait!");

```
## Polymorphism
* Polymorphism is the _**ability of parent and child classes to define methods with the same name**_
* _**Method execution is based on the class definition of the method**_
```
// Ex1
// Polymorphism example
// Abstract class to handle geometric shapes
abstract class Shape {
  // ...
  abstract protected function calcArea();
  // ...
}

class Circle extends Shape {
  // ...
  public function calcArea($radius) {
    // calculate circle area
  }
}

class Rectangle extends Shape {
  // ...
  public function calcArea($width, $height) {
    // calculate rectangle area
  }
}

// Polymorphism at work - method to calculate circle area is invoked
$circle = new Circle();
$circle->calcArea(2);

// Polymorphism at work - method to calculate rectangle area is invoked
$rect = new Rectangle();
$rect->calcArea(3, 4);
```

## Late Static Binding
* Late static binding is a feature  which can be used to reference the called  
  class in a context of static inheritance
* Can be used to achieve _**Polymorphism**_ with static methods/inheritance
* Supported in PHP 5.3+
```
// Ex1
class Foo {
   public static function baz() {
     // return $this won't work since baz() is a static function
     return new self();
   }
   
   public function msg() {
     return __CLASS__;
   }
}

// $x is a Foo object
$x = Foo::baz();       
echo "{$x->msg()}\n";  // 'Foo'
```

* You get a Foo even if using child class static qualifier

```
// Ex2
class Bar extends Foo {
  public function msg() {
     return __CLASS__;
   }
}

// $z is also a Foo object
$z = Foo::baz();       
echo "{$z->msg()}\n";  // 'Foo'

// use child class static qualifier
// $z is still a Foo object !
$z = Bar::baz();       
echo "{$z->msg()}\n";  // 'Foo'
```

* To achieve _**Polymorphism**_ substitute the qualifier keyword ```static```
  for ```self``` when returning the object

```
// Ex3
class Foo {
   public static function baz() {
     // return $this won't work since baz() is a static function      
     return new static();
   }

   public function msg() {
     return __CLASS__;
   }
}

class Bar extends Foo {
  public function msg() {
     return __CLASS__;
   }
}

// $wow is a Foo object
$wow = Foo::baz();  
echo "{$wow->msg()}\n";  // 'Foo'

// $wow is Bar object, even though baz() is defined in  Foo parent
$wow = Bar::baz();  
echo "{$wow->msg()}\n";  // 'Bar'
```

## Namespaces
* [composer-psr4-example](https://bitbucket.org/raynaldmo/composer-psr4-example/src/master/)
* [Namespaces and PSR-4 Autoloading example with Composer](http://joequery.me/code/composer-psr4-example/)
* PHP Namespaces provide a way _**to group related classes, interfaces,**_
  _**functions and constants**_
* Use namespaces to prevent naming collisions between application code  
(code libraries, included code etc.)

```
// Ex1
file /User/raynaldmo/projects/app/Department.php

// namespace declaration must be on first line of file
// If not using class autoloading, namespace can have any arbitrary name 
// and need not match class file directory structure
namespace MyNamespace\Company;

class Department {
    private $_name;
    function __construct($name) {
        $this->_name = $name;
    }
    public function getName() {
      return $this->_name;
    }
}

// standalone function
function process_department($department) {
  // ....
}

// standalone constant
const DEPARTMENT_ID = 100;

file /User/raynaldmo/projects/app/Employee.php

namespace MyNamespace\Company;

class Employee {
  private $_name;
  function __construct($name) {
    $this->_name = $name;
  }
  function getName() {
    return $this->_name;
  }
  ...
}

function process_employees() {
  // ....
}

file /User/raynaldmo/projects/app/namespace1.php

// Because we are not using any class loading mechanism we need to 
// explicitly load the class files
// Application file and class files are in the same directory
require('Department.php');
require('Employee.php');

// Create departments
// We don't use 'use' operator and specify the fully qualified class names
// Best practice to always use leading \ when specifying fully qualified 
// class name
$hr = new \MyNamespace\Company\Department('Human Resources');
$id = \MyNamespace\Company\DEPARTMENT_ID;
$res = \MyNamespace\Company\process_department($hr);
// ....

// Create employees:
$emp1 = new \MyNamespace\Company\Employee('Sam Smith');
// ....
```
* Use ```use``` operator for aliasing class names
```
// Ex2
file /User/raynaldmo/projects/app/namespace2.php

// Because we are not using any class loading mechanism we need to 
// explicitly load the class files
// Application file and class files are in the same directory
require('Department.php');
require('Employee.php');

// Use 'use' operator for aliasing class names
use MyNamespace\Company\Department;
use MyNamespace\Company\Employee;

// Create departments
$hr = new Department('Human Resources');
// ....

// Create employees:
$emp1 = new Employee('Sam Smith');
// ....
```
* Using a class from the current namespace as a type hint
```
// Ex 3
file /User/raynaldmo/projects/lib/library.php

namespace MyLibrary;

class MyClass {}

function test(MyClass $typehintexample = null) 
{
  // ...
}

// another way to use a class from the current namespace as a type hint
function test(\MyLibrary\MyClass $typehintexample = null) {
  // ...
}
```

* Extending a class from the current namespace
```
class ChildClass extends MyClass {
  // ...
}
```
* Accessing a global function and constant
```
// global function
$len = \strlen('I am a string');

// global constant
$init = \INI_ALL;
```

# Exception Handling
* [PHP Exceptions](https://www.php.net/manual/en/spl.exceptions.php)
* Exception handling is an elegant way to handle external errors
  * Database access errors
  * API errors
* PHP has a built-in ```Exception``` class
* Use ```try```, ```catch```, ```throw``` keywords/constructs to implement exception handling
```
// Ex1
function f1($val) {
  if ($val < 0) {
    throw new Exception('Value is negative);
  }
}

try  {
  $res = $f1(-1);
} catch (Exception $e) {
    echo 'Caught exception : ' . $e->getMessage() . '<br>';
}

```
*  ```Exception``` methods

```getMessage()```  
```getCode()```  
```getFile()```  
```getLine()```  
```getTrace()```  
```getTraceAsString()```

* Extending ```Exception``` class
```
// Ex1
class DatabaseException extends Exception {
  // custom handling
}

class InvalidInputException extends Exception {
  // custom handling
}

try {
  // invoke a function or method
} catch (DatabaseException $e) {
  echo 'Database error: ' . $e->getMessage();
} catch (InvalidInput Exception $e) {
  echo 'Invalid input error: ' . $e->getMessage();
} catch (Exception $e) {
  echo 'Generic error: ' . $e->getMessage();
}
```
# Dependency Injection
* Dependency injection is a way to avoid tight coupling of classes
* Dependency injection means you pass an object to a class (typically via constructor)  
instead of creating the object inside the class or creating object in global space
```
// Ex1
// Allow the use of different mailers to send user emails
interface Mailer {
  public function sendMail($message);
}

class Mailer1 implements Mailer {
  public function sendMail($message) {
    return __CLASS__ . ': ' . $message;
  }
}

class Mailer2 implements Mailer {
  public function sendMail($message) {
    return __CLASS__ . ': ' . $message;
  }
}

class User {
  protected $mailer = '';

  public function __construct(Mailer $mailer) {
    $this->mailer = $mailer;
  }
  
  public function getMailer() {
    return $this->mailer;
  }
}

$user = new User(new Mailer1());
echo $user->getMailer()->sendMail('Send mail to user.') . PHP_EOL;
// Mailer1: Send mail to user.

$user = new User(new Mailer2());
echo $user->getMailer()->sendMail('Send mail to user.') . PHP_EOL;
// Mailer2: Send mail to user.

```
# OOP Design Patterns
- A design pattern is a best practice programming approach for solving a
particular design problem.

1.  Design pattern categories
- Creation patterns create objects
* Singleton
* Factory
* Builder
* Prototype

- Structural patterns assist the creation and use of complex structures
* Composite
* Decorator
* Proxy

- Behavior patterns deals with how objects communicate and program flow
* Strategy
* Observer
* Template

2. Object creation patterns
- Singleton pattern is used when an application requires a single
instance of some class. This pattern guarantees this same single
instance is used by all application components/code

- Factory pattern is useful when the type of object to be
created isn't known until run-time. It can dynamically create
class objects based on user or other input.

3. Structural patterns
- Composite pattern is used in situations where a single entity and
a collection of these entities need the same functionality

Ex. Form and individual form elements need to be displayed,
validated, added, removed etc.

4. Behavioral patterns
- Strategy pattern allows algorithms to process objects to change
dynamically

# PHP 7
* PHP 7 adds the following features (over PHP 5)
  * Scalar Type Hinting
  * Compound Type Return Declaration
    * _**Note:**_ PHP 5 already supports Compound type hinting
  * Nullable Types _(PHP 7.1)_
  * Improved Error Handling
  * Private Constants
  * ```iterable``` Pseudo-Type _(PHP 7.1)_
  * Multi Exception Catch _(PHP 7.1)_

## Scalar Type Hinting
* [PHP 7 Type Hinting in Drupal 8 Module](https://github.com/aghan/typed_drupal)
* Scalar typing hinting does type checking for scalar variables  
```boolean```,  ```integer```, ```float```, ```string```
* Scalar type hinting includes:
  * Scalar return type declaration _(return type hinting)_
  * Scalar parameter declaration   _(parameter type hinting)_
* Using Scalar type hinting is optional
  * Existing PHP code/scripts can remain un-changed
* Scalar type hinting has _**two modes**_
  * _**Weak mode**_ - _default mode_
    * Type conversion of variables is automatically done when needed
    * Conversion rules are the same as in PHP 5
    * Type hints can lead to un-expected results
    * Built-in PHP functions behave the same as in PHP 5
  * _**Strict mode**_ - _must be explicitly turned on_
    * Add ```declare (strict_types = 1)``` on first line in PHP file
    * Can be enabled on a file by file basis
    * Parent and include file(s) are not affected
    * Data type checking is enforced
    * Only type conversion allowed is float type will accept integer argument
      * No other type conversion is allowed.
    * Strict mode also applies to built-in PHP functions
* Valid scalar data types for type hinting
```bool```, ```int```, ```float```, ```string```
* Invalid types for type hinting
 ```null```,  ```void```, ```mixed```
```
// Ex1
// Type hint for parameters and return value
function add(int $a, int $b) : int {
    return $a + $b
}
```
### Scalar Return Type Declaration
* Specifies the scalar data type of a return value
* _**Mode is determined by file where function is defined**_
* Weak mode
  * Return type is cast to the specified type
* Strict mode
  * Return type must match the specified type (or Uncaught TypeError is thrown)

### Weakly type-checked return values
```
// Ex1
// Weakly type-checked return values
// In weak mode, the return value is cast to the specified type
function getInteger($input) : int {
    return $input;
}

function getFloat($input) : float {
    return $input;
}

function getString($input) : string {
    return $input;
}

function getBoolean($input) : bool {
    return $input;
}

echo getInteger(4.5);  // 4,    type == 'integer'
echo getFloat(4.5);    // 4.5   type == 'double'
echo getString(4.5);   // "4.5" type == 'string'
echo getBoolean(4.5);  // 1     type == 'boolean'
```

### Strictly type-checked return values
```
// Ex2
// Strictly type-checked return values
// The return value must be of the declared type

// Strict/weak mode declaration takes effect in file which has function declaration
declare(strict_types=1);

function getInteger($input) : int {
    return $input;
}

function getFloat($input) : float {
    return $input;
}

function getString($input) : string {
    return $input;
}

function getBoolean($input) : bool {
    return $input;
}

echo getInteger(4.5)  // Uncaught TypeError (integer must be returned)
echo getFloat(4.5)    // 4.5
echo getString(4.5)   // Uncaught TypeError (string must be returned)
echo getBoolean(4.5)  // Uncaught TypeError (boolean must be returned)
```

### Scalar Parameter Declaration
* Specifies the scalar data type of function parameters
* _**Mode is determined by file that calls the function**_
* If weak mode is specified in file that calls the function:
  * Parameters are cast to specified data type
* If strict mode is specified in file that calls the function
  * Parameters must match the specified type (or Uncaught TypeError is thrown)

### Weakly type-checked parameters
```
// Ex1
// Turn on or turn off strict mode
// With parameter type hinting strict/weak mode declaration takes effect in
// file that makes function call
declare(strict_types=1);

function addIntegers(int $a, int $b) {
    return $a + $b;
}

function addFloats(float $a, float $b) {
    return $a + $b;
}

function upperRev(string $a) {
    return strtoupper(strrev($a));
}

function isItTrue(bool $a) {
    return $a ? 'true' : 'false';
}

// don't enforce parameter type checking
// declare(strict_types = 1);
echo addIntegers(4.5, 3.4)   // 7
echo addFloats(5, '3')       // 8
echo upperRev(12345)        // '54321'
echo isItTrue(3.6)          // 'true'
```

### Strictly type-checked parameters
```
// Ex2
// enforce parameter type checking
declare(strict_types = 1 );
echo addIntegers(4.5, 3.4)  // Uncaught TypeError
echo addFloats(5, '3')      // Uncaught TypeError
echo upperRev(12345)        // Uncaught TypeError
echo isItTrue(3.6)          // Uncaught TypeError
```

### Scalar Type Hints Summary
* Return type declarations
  * _**Mode is determined by the file that defines the function**_
* Parameter type declarations
  * _**Mode is determined by the file calling the function**_
* Weak mode casts values to the specified type
* Strict mode enforces use of the specified type
* Mode also applies to PHP built-in functions

## Compound Type Return Declaration
* Specifies compound data type returned by a function or method
  * Valid compound types
    * ```Class name```, ```Interface name```, ```self```, ```parent```, ```array```, ```callable```
* Specifying the return type is _**optional**_, but if used prevents unintended  
return values.
* Forces sub-classes to return expected data type
* Forces interface method implementation to return expected data type
* Specifying return type is a robust way of documenting return type information
* Returning wrong data type generates fatal TypeError exception
* Restrictions
  * Return types can't be specified on class constructors, destructors, or clone  
methods
  * Can't specify multiple return types
  * Returning ```mixed```, ```null``` or ```void``` is not permitted

* Syntax
```
function F1() : datatype {
  // function body
}
```
```
// Ex1
function F1($string)  : array {   // <=== specify array return type
    if (empty($string) || is_null($string)) {
        return '';
    }
    $arr = explode(' ', $string);
    return array_map('strtoupper', $arr);
}

$input = 'one two three';

// array is returned no error
$output= F1($input);

$input = '';

// string is returned
// Uncaught TypeError exception is generated
$output = F1($input);
```

### Nullable Types
* In _**Strict Mode**_, allows return value to be ```null```
```
// Return string or null
function S($input): ?string {   <=== note the ?
    return $input;
}

// Return specified data_type or null
function F($input): ?<data_type> {   <=== note the ?
    ...
    return $someData;
}
```
* In both _**Strict and Weak Mode,**_ allows function parameters to be ```null```
```
// $input can be string or null, $input parameter IS required
function S(?string $input): <data_type> {
    ...
    return $someData;
}

// Compare above to below
// $input can be string or null, $input parameter is NOT required
function S(string $input = null): <data_type> {
    ...
    return $someData;
}
...

```

## Error Handling
* In PHP 7 most fatal errors are handled like exceptions
  * Fatal errors are _**not**_ exceptions and are implemented in a separate ```Error``` class
  * Fatal errors throw _Uncaught Error_
  * Fatal errors are caught by ```Error``` data type
  * For all objects created in try clause ```_destruct()``` method will be called  
  (if defined)
```
// Ex1
try {
  $obj = new Class1();
  // Code that causes fatal error (divide by zero etc.)
  ...
} catch (Exception $e) {
   echo $e->getMessage() . ' ';
} catch (Error $e) {               <=== catch fatal errors
    echo $e->getMessage() . ' ';
} finally {
   echo 'Finally block called';  <=== finally clause will be executed too
}
```

## Throwable Interface
* PHP 7 adds the ```Throwable``` interface to consolidate _**Exception**_ and _**Error**_ handling
* Specify ```Throwable``` in catch block to catch Exceptions _**and**_ Errors
* ```Exception``` implements ```Throwable```
* ```Error``` implements ```Throwable```
  * ```TypeError``` extends ```Error``` - thrown for data type mismatches
  * ```ParseError``` extends ```Error```
  * ```AssertionError``` extends ```Error``` -  assert condition isn't met
* Throwable interface methods:  
```getMessage(), getCode(), getFile(), getLine(), getTrace()```    
```getTraceAsString(), getPrevious(), __toString()```  
* Custom classes can't implement ```Throwable``` interface directly
* Custom classes must extend ```Error``` or ```Exception``` class

```
// Ex2
try {
  // Code that may throw an Error or exception
} catch (Throwable $e)
  // 
```

# Error Reporting
* Display errors in browser - Can also set in php.ini file
```
ini_set('display_errors', '0'); // don't show errors in browser
ini_set('display_errors', '1'); // show errors in browser
```
* Display startup errors
```
ini_set('display_startup_errors', '1');
```
* Set error level
```
error_reporting(E_ALL);             // report all errors
error_reporting(0);                 // report no errors
error_reporting(E_ALL & ~E_NOTICE); // suppress notices
```
* Suppress errors with ```@``` symbol
```
@f1();
$res = @f2($a, $b, $c)
```
* Triggering an error - use ```trigger_error()``` function
```
$message = 'An event of interest occurred';
trigger_error($message, E_USER_NOTICE);
trigger_error($message, E_USER_WARNING);
trigger_error($message, E_USER_ERROR);
```
* Define custom error handler
```
function error_handler($e_number, $e_message, $e_file, $e_line, $e_vars) {
  ....
}
set_error_handler('error_handler');
```

# Logging
* Configuration
```
ini_set('log_errors', '1'); // always log
ini_set('log_errors', '0'); // don't log
```
* Use ```error_log()``` function to log errors
```
$message = 'An error occurred';
error_log( $message, 0);                    // log message to /var/log/syslog
error_log( $message, 3,  /var/tmp/log.txt); // log message to file
error_log ($message, 1, $contact_email);    // Send email.
```
* Example - custom error handler
```
$debug = 1;
$admin_path = './';
define ('APPLOG', '/app_log.txt');

function error_handler($errno, $errstr, $errfile, $errline, $errcontext) {
  global $debug, $admin_path;

  $levels = array (
    E_WARNING =>  "Warning",
    E_NOTICE =>  "Notice",
    E_USER_ERROR =>  "User Error",
    E_USER_WARNING =>  "User Warning",
    E_USER_NOTICE =>  "User Notice",
    E_STRICT =>  "Strict warning",
    E_RECOVERABLE_ERROR =>  "Recoverable error",
    E_DEPRECATED =>  "Deprecated feature",
    E_USER_DEPRECATED =>  "Deprecated feature"
  );

  $message = date( "Y-m-d H:i:s - ");
  $message .= $levels[$errno] . ' ('. $errno . ')'. " : $errstr in $errfile,
  line $errline\n";

  // $message .= 'Log to file ' . $admin_path . APPLOG . "\n\n";

  $message .= "Variables:\n";
  $message .= print_r( $errcontext, true ) . "\n\n";

  if ($debug) {
    // error_log( $message, 0);
    // error_log( $message, 3,  $admin_path . APPLOG);
    file_put_contents( $admin_path . APPLOG, $message, FILE_APPEND);
  } else {
    // error_log ($message, 1, $contact_email); // Send email.
    // error_log( $message, 3,  $admin_path . APPLOG);
    file_put_contents( 'php://stderr', $message);

    $ok = array(E_NOTICE, E_USER_NOTICE, E_WARNING, E_USER_WARNING);
    if (! in_array($errno, $ok)) {
      die('<div style="color:orangered"><<A system error occurred.
          Try reloading the page.>></div>');
    }
  }
}
set_error_handler('report_errors');
```
# PHP 8.0+
* [PHP 8.0: What's New and Changed](https://php.watch/versions/8.0)

# Preserving State
* Browser/client requests to a web server _**are independent of any previous requests**_
* When a Web server receives a request to run a PHP script, the server loads 
the script into its memory, runs it, then removes all trace of it from memory
* In many applications though (shopping cart, user management. ) there is a need  
to preserve the current state of a user's interaction with an application from  
one request to the next
* There's basically _**four**_ ways to preserve application state between browser requests
  * Use hidden fields in forms
  * Query strings - _store small amount of data in URL_
  * Cookies - _store larger amount of data in browser_
  * Sessions - _securely store even larger amount of data on server_
    * Data is stored in file or database on server

## Form Hidden Fields
* Each time script is run, update ```value``` to keep state
```
<form action="file.php" method="get">
  ....
  <input type="hidden" id="action" name="action" value="xxx">
  ...
</form>
```
## Query Strings
* Query string in URL appears after ```?``` and consists of ```name=value``` pairs separated by ```&```
```
https://www.example.com/page1.php?name=Fred&status=Active
```
* Get method in form will populate form variables as query string in URL
  * The entire query string will be visible in browser address bar
* Query string/URL can also be put in links
```
// Ex1
<a href="page1.php?name=Ray&status=Active>Status</a>
```
```
// Ex2
// index.php
$name = 'Ray';
$status = 'Active';
$qs = "name=$name&status=$status";
echo '<p><a href="info.php?' . $qs . '">Info</a></p>';
....

// info.php
// get $name and $status variables
$name = $_GET['name'];
$status = $_GET['status'];
```
* Using this mechanism data/state is passed from ```index.php``` script to ```info.php``` script
```
// Ex3
// If a variable is present in the query string of a URL, even if it has no
value assigned to it, it is set in the appropriate Superglobal array
...
http://www.example.com/set.php?status=&search=president
...
sets $_GET['search'] to president and $_GET['status'] to the empty string
```
* Only certain characters can appear in a query string - e.g. no spaces
* Use ```urlencode()``` to encode each variable or use ```http_build_query()```

## Cookies
* Cookies are a _**mechanism for storing data (small text strings) in a browser**_
* Server tells browser to store (set) cookies via HTTP header
* Browser sends cookies (in HTTP header) for each server request
* This enables a web app to recognize requests from the same user/browser

* ```setcookie()``` is used to set cookie in browser and must be called before any  
output is sent to the browser
```
setcookie(name, value, expires, path, destination, secure, httpOnly);

name      // name of cookie
value     // value of cookie
expires   // time that cookie should expire - unix timestamp
path      // path that browser should send cookie to
domain    // domain name (www.example.com) browser sends cookie to
secure    // if set, only send cookie if https connection
httpOnly  // if set, cookie is only accessible via http
          // e.g. cannot access cookie via JavaScript
```
```
// Ex1
setcookie('fontSize', 3, time() + 60*60*24, '/', 'www.example.com', false, true);
```
```
// Ex2
setcookie('fontSize', 3); // cookie lasts until browser is closed
```

* Access cookie via ```$_COOKIE[]``` superglobal array
* Always validate and/or filter cookie before using
```
print_r($_COOKIE);
echo $_COOKIE['fontSize']; // 3
```
* Delete cookie
```
setcookie('fontSize', '', time() - 3600); // set expires to time in past
```
```
// Ex3 - user login/logout
...
if (loginOk) {
  $user_name = $_GET['user_name']);
  // filter/validate $user_name
  // ...
  setcookie('user_name', $user_name);
  //....
}
...
// Access cookie
// ...
if (!isset($_COOKIE['user_name'])) {
  // user not logged in, redirect to login page
}
// ...
```
## Sessions
* Much like setting a cookie, starting a session will enable a web app to  
recognize subsequent requests from the same user/web browser
* Session data is stored in flat files in the server’s /tmp directory by default
  * Session data can also be stored in a database or memcache
* To start a session, call ```session_start()``` and populate ```$_SESSION[]``` superglobal
array
```
// Ex1
session_start();
if (! isset($_SESSION['visits'])) {
    $_SESSION['visits'] = 0;
}
$_SESSION['visits']++;
print 'You have visited this site '. $_SESSION['visits'] .' times.';
```
* To destroy a session, use ```session_destroy()```
  * Also deletes ```PHPSESSID``` cookie and clears ```$_SESSION[]``` superglobal array
```
...
if(isset($_COOKIE[session_name()])) {
  setcookie(session_name(), '', time() - 3600, '/');
}
$_SESSION = array();
session_destroy();
```

# Security
## Data Validation
* **_TODO_** - data validation routines

## Cross-Site Scripting (XSS)
* Malicious code (html or JavaScript) is entered by user in a form or URL and
re-displayed in a browser
* Or malicious code is retrieved via AJAX
* Solution -
* Use the following functions to convert html tags to entities or  
strip tags altogether before sending to browser
```
htmlentities($string)
htmlspecialchars($string)
striptags($string)
```
## SQL Injection
* User/hacker enters form or url data that results in database access on server
* Potential exists that entered data can be used to add, delete or change  
database data
```
// Ex1
// User enters the following data in a form
User name: jsmith' or 1=1; --
Password: blank
...

// Extract values from $_POST[] superglobal array
$username = "jsmith' or 1=1; --";  // -- is a comment in an SQL statement
$passwd = 'blank';
...

// Query database with the following
$sql = "select * from users ";
$sql .= "where username = '${username}' ";
$sql .= "and password='${passwd}'";

...
echo $sql;
// select * from users where username='jsmith' or 1=1; --' and password='blank'
```
* In the above resulting sql, the select statement retrieve all users instead of
just user jsmith
* The 'malicious code' is single quote in the entered username
* Solutions
  * Give limited privileges to application database user (dis-allow ability to
    drop tables, truncate tables etc.)
  * Sanitize input for SQL
    * Use ```msqli_real_escape_string()```
  * Use prepared statements
    * Using a prepared statement, sql string is parsed and validated first, if 
      ok then call ```msqli_stmt_execute()```

## Cross-site Request Forgery (CSRF)
* Hacker tricks user into making a request to a third-party malicious website

// Example
1. User logs in to bank account
2. User navigates away from window but doesn't log out - session is still open
3. User accesses malicious site with the following image link

<img src="https://bank.com/transfer?amount=1000&to=987654321/>

- If user click on the above link he may in-advertenly transfer money from his
account to given (hacker) account

Solution:

1. Only use POST requests for making changes (modifying database etc.)
Clicking a link or an image will always generate a GET request to the server

2. For forms that do generate a POST request, store user token in form
hidden field and validate token when processing POST request

# Time & Date

# File System

# Database
* PDO (PHP Data Objects) is a PHP extension through which we can access  
and work with databases
* PDO has the following features
  * Works with a variety of databases MySQL, MariaDB, PostgreSQL, SQLite, Oracle
  * Object oriented at its core
  * Provides better protection against hackers
* **Examples (TBD)**

# Forms
* [How To Retrieve HTML Form Data With PHP](https://www.ostraining.com/blog/coding/retrieve-html-form-data-with-php/)
* Basic Form
```
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Basic Form</title>
</head>
<body>
<!-- Same file will process form -->
<form action="<?php echo $_SERVER['PHP_SELF']?>" method="post">
  <p>Username</p>
  <input type="text" name="username">
  <p>Email</p>
  <input type="text" name="email">
  <br><br>
  <input type="submit" name="submit" value="Register">
</form>

<?php
// Same file will process the form
if (isset($_POST['submit'])) {
  $username = $_POST['username'];
  $email = $_POST['email'];

  echo "<p>Username : " . $username . "</p>";
  echo "<p>Email: " . $email . "</p>";
}
?>
</body>
</html>
```
# Packagist and Composer
* Packagist is a PHP code repository
* Composer is a dependency manager which allows code download from Packagist

# Autoloading
* Autoloading allows us to use PHP classes without the need to ```require()``` or ```include()```