# Introduction
If statements allow you to test for a condition before actually executing logic and adding commands. They are only run at compile time and therefore do not add conditional checking through commands.

# Basic If Statement
You can create an if statement by using the `if` keyword, followed by a boolean/conditional statement in between parentheses (`(` and `)`) and lastly a code block with curly brackets (`{` and `}`).

Example:
```javascript
var $hey = 5;

// if $hey is equal to 5
if ($hey == 5) {
	say hey is equal to 5;
};
```

# Else If
You can also add `else if` statements, which will test their condition *only* if the previous condition returned false. You can use more than one `else if` statement, and are not required to use before an `else`.

Example:
```javascript
var $hey = 5;

// Checks if $hey is bigger than 6
if ($hey > 6) {
	say hey is bigger than 6;
} // This will only be checked if the if statement above was false
else if ($hey == 5) {
	say hey is equal to 5;
} // You can chain more than one else if statement
else if ($hey < 5) {
	say hey is less than 5;
}
```

# Else
Else statements are just a way to run something if all of the previous `if` and `else if` statements returned false. Else statements are also optional.

Example:
```javascript
var $hey = 5;

// Checks if $hey is bigger than 6
if ($hey > 6) {
	say hey is bigger than 6;
} // If it's 5
else if ($hey == 5) {

} // None of the above
else {
	say hey;
}
```

# Conditions
Your conditions statements just need to be return a boolean value, here are a some symbols you can use to compare values: the `==` (equal) and `!=` comparison symbols are available for every data type, and the comparison symbols: `<` (less than), `>` (greater than), `<=` (less than or equal to), `>=` (greater than or equal to) are also available for numbers.

You can also include more than one condition with the `&&` (and) and `||` (or) symbols.

Example:
```javascript
// true if hey is bigger than 5, AND isn't 6
($hey > 5 && $hey != 6)


// true if hey is bigger than 5, OR is smaller than 2
($hey > 5 || $hey < 2)
```
