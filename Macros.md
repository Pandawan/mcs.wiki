# Introduction
Macros are the equivalent of programming functions. You can call them to execute a specific code block anywhere inside your code.

# Basic Macro
You can declare a `macro` with a name, followed by optional parameters inside the parentheses (`(` and `)`). Parameters are just variables which are only given a value when the macro is called.

Example:
```javascript
// Declare a macro with one parameter
macro macroName ($parameter) {
	// Add some code here
};

// Call it like this
macroName(5);
// In this example, the value of $parameter inside the macro is 5
```

# Commands Inside Macros
Any command that you put inside a `macro` will be added at the top of the line that calls that `macro`.

Example:
```javascript
// Declare the macro
macro aCommandMacro () {
	say Watch out!;

	say Are you okay?;
};

// Use it
say before a macro;
aCommandMacro();
say after a macro;

// Will become
say before a macro
say Watch out!
say Are you okay?
say after a macro
```

# Return a Value From a Macro
Macros can also return values if you need to modify variables or just about anything. Use the `return` keyword at the end of your `macro`. (Anything after the return will not execute.)

Example:
```javascript
// Declare the macro
macro add($variable1, $variable2) {
	return $variable1 + $variable2;
}

// Call it
say add(5, 2);

// Will become
say 7;

// Returning a value from a macro will not add it anywhere in the function
// Unless it is used in a command
add(5, 2);
// This will not output anything in your function
```

# Built-in Macros
As of now, there is only one built-in macro, which you can use to create arrays quickly.
## Range()
The built-in `range()` macro has one required parameter and two optional ones, it returns an array of numbers.

Example:
```javascript
// With only one parameter (end)
var $range1 = range(5);
// Will become [1, 2, 3, 4, 5]

// With two parameters (start, end)
var $range2 = range(0, 5);
// Will become [0, 1, 2, 3, 4, 5]

// With three parameters (start, end, step)
var $range3 = range(0, 5, 0.5);
// Will become [0, 0.5, 1, 1.5, 2, 2.5, 3, 3.5, 4, 4.5, 5]
```
