# JavaScript
* A complete JavaScript implementation is made up of

1. The core (ECMAScript)
2. Document Object Model (DOM)
3. Browser Object Model (BOM)

1. ECMAScript/ECM-262 describes the JavaScript language
* syntax
* data types
* statements
* keywords
* reserved words
* operators
* objects

2. DOM
* DOM is an API for manipulating web page contents
* Each part/element of a page is a type of node
* With the DOM API, page elements/nodes can be removed, added, replaced or
modified

3. BOM
* BOM is an interface for manipulating browser components (windows, frames etc.)
* Pop-up new browser windows
* Move/resize/close windows
* Implements:
  * ```navigator``` object (provides detailed info about browser)
  * ```location``` object (provides detailed info about page loaded in browser)
  * ```screen``` object (provides info about screen resolution)
  * custom objects such as XMLHttpRequest object (used for AJAX)

## Data Types
* In JavaScript all datatypes are objects or have an object representation
* JavaScript has Five simple _**primitive**_ data types
  * Undefined
  * Null
  * String (UTF-16)
  * Number
  * Boolean

* JavaScript has Two reference types
  * Object
  * Array

* Because of _loose typing_, there needs to be a way to determine data type
* Use ```typeof``` operator to determine a variable's type
```
var u = undefined;
var n = null;
var s = 'fruit';
var num = 100;
var b = true;
var o = { x : 1 };
var a = [1, 'orange', { x : 1 }];

typeof u;     // 'undefined'
typeof n;     // 'object'
typeof s;     // 'string'
typeof num;   // 'number'
typeof b;     // 'boolean'
typeof o;     // 'object'
typeof a;     // 'object'
```

## Primitive Types
### Undefined Type
- Undefined is a JS data type with single/special value of undefined

var x;
// var y;
var z = undefined;
typeof x == 'undefined';  // true, x never assigned a value
typeof y == 'undefined';  // true, y never declared
typeof z == 'undefined';  // true, z set to undefined

### Null Type
- Null type has only one value, null
- null usually represents an empty object pointer
- When defining a variable meant to hold an object but value hasn't been
assigned, set it to null

var obj = null;
typeof obj;   // 'object';
typeof null;  // 'object';

### Boolean Type
- Boolean type has two values, true or false

var on_off = true;

- Cast to Boolean

var message = 'I am a message';
var bool = Boolean(message);  // bool == true;

- Type conversion

if (message) {  // message is automatically converted to Boolean type
  //
}

### Number Type
* Number type uses IEEE-754 format to represent both integers and floating
point values (represented as 64-bit floating point)
* Because of rounding errors avoid testing for specific floating point values
```
var a = 0.1;
var b = 0.2;

if ( (a + b) == 0.3 ) { // avoid testing for specific floating point value
  //
}
```
- To test if a variable is a Number, use isNaN() function

isNaN(1);       // false
isNaN('blue');  // true
isNaN('1');     // false

- Use Number(), parseInt(), parseFloat() to convert non-numeric values
into numbers;

var x = parseInt('1');
console.log(x);   // 1
typeof x;         // 'number'

var n = parseInt('not a number');
n;          // NaN
isNaN(n);   // true

- Unary + operator can also do string to number conversion

var str = '70';
typeof str;             // 'string'
var num = +str;
typeof num == 'number'; // true

### String Type
- A string in JavaScript is a sequence of zero or more 16-bit unicode (UTF-16)
characters/values

- Length of a string is number of 16-bit values

var s = 'fruit';
s.length;   // 5

- Strings are immutable. Once a string is created, its value can't be
changed.

- To change a string, the original value is destroyed and a new string is
created

var s = "This is a string";

// Original string, s, is destroyed and new string, s, is created to hold
// contents
s += "... add more";

- Use toString() method to convert numbers, booleans, objects to
string representation

var age = 54;
age.toString(); '54';

### Type Conversion
- Every time an operator or a statement expects a value of a certain type
but a different type is give, JS does automatic type conversion

1. + operator

- When one operand is a string and the other is not, the other operand is
converted to a string and the result is concatenated

- In any other case (neither operand is a string), the operands are converted
to numbers and the results are added.

// Examples
var s = "The answer is " + 42;  // "This answer is 42"
var s1 = 3 + 4 + "5";           // "75"
var x = 3 + 5;                  // 8
var y = 1 + true;               // 2
var z = null + false;           // 0

2. -, *, /, %, ++, -- arithmetic operators

- Non-numeric operands are converted to numbers

3. == operator

- Non-numeric operands are converted to numbers

// Examples
"0" == true;  // converts to 0 == 1, comparison is false
"3" == 3;     // converts to 3 == 3, comparison is true

4. <, >, <=, >= relational operators

- Non-numeric operands are converted to numbers

// Examples
true < 2;     // converts to 1 < 2, true
true < null;  // converts to 1 < 0, false
"3" < 4;      // converts to 3 < 4, true

5. && and || logical operators

- No type conversion is performed

var a = 0 || "4";
a;                // "4"
var b = 0 && "4";
a;                // 0

### Falsy Values
* In JavaScript the following values are considered to be false

1. false
2. 0
3. ""   // empty string
4. NaN
5. null
6. undefined

## Operators
1. ++, -- increment/decrement operators

- Works with any data type (number, string, boolean, object)

- Non-numeric operand is converted to a number. If operand is an object,
define valueOf() function for custom handling;

// Example
var obj = {x : 1, valueOf : function() { this.x++; return x;} };
++obj;  // 2
++obj;  // 3

2. +, - unary operator

- Performs numeric conversion

// Example
var s = '01';
+s;     // 1, same as parseInt(s) or Number(s);
-s;     // -1

3. !, &&, || operators

a. Logical NOT (!)
- Can be applied to any type. Always returns a Boolean value

// Examples
!false      // true
!"blue"     // true
!0          // true
!NaN        // true
!""         // true
!12345      // false
!{}         // false

- Use to convert a value to its Boolean equivalent

// Examples
var b = !!"blue";   // typeof b == 'boolean', b == true
var b = !!0;        // typeof b == 'boolean', b == false
var b = !!NaN;      // typeof b == 'boolean', b == false
var b = !!"";       // typeof b == 'boolean', b == false
var b = !!12345;    // typeof b == 'boolean', b == true

b. Logical AND (&&)
- Can be used with any operand type

- Used as 'short circuit' operator
If first value determines result, second value is never evaluated

// Examples
var found = false;
var res = found && undeclaredVariable;  // res == false

var found = true;
var res = found && undeclaredVariable;  // throws reference error

var res = "" && {};   // res == "" (null string)
var res = {} && "";   // res == "" (null string)

var res = "I am a string" && {};    // res == {}
var res = {} && "I am a string";    // res == "I am a string"


c. Logical OR (||)
- Also used as 'short-circuit' operator
If first operand evaluated to true, second operand is not evaluated

// Example
var someObj;

// Assign obj to empty object if someObj is null of undefined
// someObj must be declared, otherwise reference error is thrown
var obj = someObj || {};  // obj == {}

var someObj = { x : 1 };
var obj = someObj || {};  // obj == { x : 1 }