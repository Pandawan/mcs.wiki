# Introduction
Variables allow you to hold and modify data. They can hold any value but also have built-in types to allow for easier manipulation. Variables must start with a `$` symbol whenever used ([click here](#using-the-symbol) for more info on how to use the `$` symbol without a variable).

# Declaring a Variable
To declare (or create) a variable, you use the keyword `var`.
```javascript
// Declaring variable myNumber with a value of 10
var $myNumber = 10;
```

# Setting a Variable
If a variable already exists and you want to change it, you can do so like this:
```javascript
// Set variable myNumber to 5
$myNumber = 5;
```
Because variables don't have a fixed type, you can declare a variable with a type and set it with another:
```javascript
// Declaring variable myVar with a value of 50
var $myVar = 50;

// Setting it to Hello
$myVar = "Hello";
```

# Using a Variable
When compiling, `mcs` will convert any references of a variable into its value. For example:
```javascript
var $myVar = "My Variable";

// Use the variable
say $myVar;

// Will compile to
say My Variable
```

# Global Variables
Variables can be declared and modified at the root of your `mcs` file, in which case you can use them anywhere. See [Scope](https://github.com/PandawanFr/mcs/wiki/Syntax#scope) for more info.
```javascript
// Valid
var $greet = Hello, how are you;
$greet = Hi, how are you;

function hello {
	say $greet;
};
```

# Built-In Types
**Variables can hold any data**, but there are 4 built-in types which allow for extra functionality and ease of use.
- [Strings](#strings): Any text or data.
- [Numbers](#numbers): Any integer or decimal number.
- [Booleans](#booleans): A true or false statement.
- [Arrays](#arrays): A list of multiple values of any type.


## Strings
A string is any text included between two quotation marks (`"`). When compiled, strings lose their quotation marks so make sure that you [escape](https://en.wikipedia.org/wiki/Escape_character#JavaScript) your own. You can also use variables or other logic inside strings using an [Evaluation Block](https://github.com/PandawanFr/mcs/wiki/Evaluation-Blocks).

Example:
```javascript
// This
var $text = "Lorem ipsum dolor sit amet, consectetuer adipiscing elit.";

say $text;

// Will compile to this
say Lorem ipsum dolor sit amet, consectetuer adipiscing elit.
```

## Numbers
Numbers work similarly to how they do in JavaScript, you can do simple math such as `+` (addition), `-` (substraction), `*` (multiplication), `/` division, as well as comparison such as `<` (less than), `>` (greater than), `<=` (less than or equal to), `>=` (greater than or equal to).

Example:
```javascript
var $math = 1 + 2;
$math = $math / 3;
// $math is 1
```

## Booleans
A boolean is an expression which evaluates to either *true* or *false*. They can be represented using the `true` and `false` keywords, the `==` (equal) and `!=` comparison symbols, and (when using numbers) the comparison symbols: `<` (less than), `>` (greater than), `<=` (less than or equal to), `>=` (greater than or equal to).

Booleans are useful when using [if statements](https://github.com/PandawanFr/mcs/wiki/If-Else-If-Else).

Example:
```javascript
// $aBoolean is always true
var $aBoolean = true;

// $anotherBoolean is true only if $x is less than 4
var $anotherBoolean = ($x < 4);
```

## Arrays
Arrays are like lists of values. They are delimited with square brackets (`[` and `]`) and separate each value with a comma (`,`). They can hold any value of any type. You can access an array's value using its name, followed by `[i]`, where i is the index of the value (the index starts at 0).

Example:
```javascript
// An array with three values
var $myArray = [ 5, true, "a string" ];

// Get the value in index 0, in this case 5
var $aVal = $myArray[0];

// Set the value at index 4 to 20 (this would add 20 at the end of the array)
$myArray[4] = 20;
```
