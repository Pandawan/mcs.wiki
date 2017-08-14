# Introduction
Minecraft Script's syntax is a mix between JavaScript and normal functions.

# Minecraft Commands
The whole point of Minecraft Script is to add extra features that don't get in the way of writing basic Minecraft functions, therefore, writing commands is just as easy as writing them in Minecraft.

```javascript
// Simply write a command like you would in functions, just don't forget the semicolon
gamerule doDaylightCycle false;

say hi;

tellraw @a[score_min=5] {"text":"Something"};
```
**Note: Never use a slash (`/`) when using a command. This will confuse the compiler.**

# Semicolons
In many languages, statements end with a period (`.`), similarly in Minecraft Script, every statement has to end with a semicolon (`;`). The last statement in a [block](#blocks) does not require a semicolon, though it is recommended to use them whenever possible.

Thanks to semicolons, you can put more than one statement on a line.

Example:
```javascript
// A normal statement
say hello world;

// Two statements on the same lines
say hi; say another statement;
```

# Blocks
A Block (or Code Block) is a group of statements which are delimited by curly brackets (`{` and `}`). Blocks also serve the purpose of creating the [scope](#scope).

Example:
```javascript
// This is a function block
function myFunction {

	// This is an execute block
	execute @a ~ ~ ~ {

		// A command inside the execute block
		say Hey, I'm a command!;

	};

};
```
Notice that even blocks need a semicolon at the end.

# Scope
The Scope is how `mcs` is able to know which variable, macro... you are using. The scope is static, meaning that you can only use variables that were declared in the same block or parent block.

It is easier to understand through examples so check those out:
```javascript
// This variable isn't declared inside any block, it will therefore be accessible anywhere
var $globalVar = 5;

function myFunction {

	// This function will only be accessible inside myFunction or its children blocks
	var $functionVar = true;

	if ($functionVar) {

		// This is valid
		$functionVar = false;

		// This is also valid
		$globalVar = 5;

		// Declaring a variable inside the if block
		var $anotherVar = "something";

	};

	// This is not valid as this is outside of the if block
	say $anotherVar;

};

// This is not valid, $functionVar was declared inside myFunction, you can't access it outside
$functionVar = false;

```
