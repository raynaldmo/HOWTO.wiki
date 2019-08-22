# PHP
* PHP (recursive acronym for PHP: Hypertext Preprocessor) is a widely-used open  
source general-purpose scripting language that is especially suited for web  
development and can be embedded into HTML

## PHP Tags
* When PHP parses a file, it looks for opening and closing tags, which are :  
```<?php and ?>```  

* These tags tell PHP to start and stop interpreting the code between them.

### Short tags
```<? echo 'this code is within short tags'; ?>```
* Code within these tags ```<?= 'some text' ?>``` is a shortcut for this code:  
```<? echo 'some text' ?>```

## Variable, Class and Function Names
* In PHP function, keywords and class names are _**case insensitive**_
* Variable names are _**case sensitive**_ and
  * must start with ```$``` sign
  * can only contain letters, numbers and underscore

## Constants
* Use ```define()``` function
```
define ('NAME', value);
// Example
define ('USERNAME', 'raynaldmo');
```
* Constants cannot be put within quotation marks to print
```
// Example
echo "Username is USERNAME";    // this won't work
echo "Username is " . USERNAME; // this works (string concatenation)
```

## Data Types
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

### Boolean Type
* Use constants ```true or false``` (case insensitive)
```
$status = true;
```
#### Converting to boolean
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

### Integer Type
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
#### Converting to integer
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
#### Convert boolean to integer
```
// TRUE becomes 1, FALSE becomes 0
$status = true;
echo intval($status); // 1
```

#### Convert float to integer
```
// floating point number is rounded down
$f = 3.14;
echo (int)$f; // 3
```

#### Convert string to integer 
* similar to C ```strtod()``` function

* If string contain characters '.', 'e', or 'E' and numeric value fits into integer 
limit (PHP_INT_MAX), string is evaluated as float.  Otherwise string is evaluated as float
```
$x = 1 + "10.5";         // float (11.5)
$x = 1 + 'robin10';      // integer (1)
$x = 1 + '10robin';      // integer (11)
$x = 1.0 + "100 apples"; // float(101.0)
```
#### Convert other types (array, object, resource) to integer
* Converting from these types to integer is undefined (or may evaluate to 0 or 1)

### Float/Double Type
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

#### Converting to float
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

#### Convert boolean to float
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
#### Convert integer to float
* Use cast or ```floatval()```

#### Convert string to float
* Use same rule for converting string to integer

#### Convert other types (array, object, resource) to float
* Converting from these types to float is undefined (or may evaluate to 0 or 1)

### Type Conversion
#### Arithmetic Operators ```+, -, *, /, %, **```
- If either operand is a float, both operands are converted to float and
result is float.

- If operand is string, string is converted to integer (or float) and result
is integer (or float). String will be converted to 0 if it can't be parsed
as a number.

- If one operand is string and other is integer, string is converted to integer
and result is integer. String will be converted to 0 if it can't be parsed
as a number.

2. Comparison Operators (==, !=, <>, <, >, <=, >= )
- If comparison is between number and string, string is converted to number
and comparison is performed numerically. If string can't be parsed to number,
it's set to 0

- Above also applies to switch statement

- Type conversion is not performed for ===, !==

3. Bitwise Operators (&, |, ^, ~, <<, >>)
- For &, | and ^, if both operands are strings, then ASCII value of characters
that make up string will be used and result is string

- Otherwise both operands are converted to integers and result is integer

// Example (TBD)

4. Logical Operators (&&, ||, and, or, xor, !)
- Both operands are converted to boolean

- Always returns boolean value - can't use && or || to set default value

// Example
$a = 0 || 'avocado';
var_dump($a) // bool(true)

- Compare with JavaScript, which would return 'avocado'

- Use ternary operator for JavaScript effect

$a = 0 ? 0 : 'avocado';

5. String Operators (., .=) - String concatenation
- Operands are treated as strings

echo 1 . 2;     // 12
echo 1 + 2;     // 3
echo '1.0 ' . 1 // 1.01

6. Array Operators (+, ==, ===, !=, <>, !===)
- + operator means union

$a = array('k1' => 1, 'k2' => 2);
$b = array('k3' => 3);
$a + $b    // k1 => 1, k2 => 2, k3 => 3

[See PHP Manual for more examples]