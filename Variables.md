# Introduction
Variables can hold any value of any type. They also work similarly to bash variables. You declare them like you would in javascript, but using them requires the `$` prefix.

# Declaring a variable
To declare (or create) a variable, you use the keyword `var`.
```javascript
// Declaring variable myNumber to a value of 10
var myNumber = 10
```

# Setting a variable
If a variable already exists and you want to change it, you can do so like this:
```javascript
// Set variable myNumber to 10
$myNumber = 5
```
Because variables don't have a fixed type, you can declare a variable with a type and set it with another:
```javascript
// Declaring variable myVar to a value of 50
var myVar = 50

// Setting it to Hello
$myVar = Hello
```

# Using a variable
When compiling, `mcs` will convert any references to a variable into its value. For example:
```javascript
var myVar = SomeVariable

// Reference that variable
say $myVar 

// Will compile to
say SomeVariable
```
This allows for nested variable creation and reduces the amount to type for similar commands.
```javascript
var selector = @a[score_myScore=10]
var myMessage = {"text": "Calling selector $selector"}

tellraw $selector $myMessage
tellraw $selector {"text": "Another message"}

// Will compile to
tellraw @a[score_myScore=10] {"text": "Calling selector @a[score_myScore=10]"}
tellraw @a[score_myScore=10] {"text": "Another message"}
```

# Info
Variables can be declared and modified at the root of your mcs file or inside a function or other code block.
```javascript
// Valid
var greet = Hello, how are you
$greet = Hi, how are you

function hello {
    say $greet
}
```