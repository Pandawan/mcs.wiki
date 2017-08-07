# Introduction
**Minecraft Script is a language that compiles into Minecraft Functions.** Writing functions can be tedious, especially when you have to write the same command over and over with little variation. Minecraft Script helps with that, its main goal is to provide extra features for you to write functions more efficiently while keeping the simplicity of Minecraft commands.

*One important aspect of Minecraft Script is: commands keep the same syntax as they do in normal functions, so you don't have to learn another way to write them.*

# How it works
`mcs` works like a pre-processor, you write your code in Minecraft Script and compile it to get your `.mcfunction` files.
None of the logic and extra features will create new commands, they are simply here to write those commands more efficiently.
At compile time, the whole logic is executed, and only commands and compiled comments (`#`) stay.

# Overview
Here is a little example of basic Minecraft Script:
```
// You can make comments that will disappear when compiled with //

// Create a function
function myFunction {

	// Create a variable
	var $myVar = "Hello, I'm a variable!";

	// Use a command with that variable inside
	say $myVar;

	// You can do basic math
	var $myNumberVar = 5 + 5;

	// And use it with any command
	scoreboard players set @a[score_myScore=5] myScore $myNumberVar;

	# You can create comments that will be compiled with the # symbol
	say And much more!;
};
```
The code above will compile to `myFunction.mcfunction` with this content:
```
say Hello, I'm a variable!
scoreboard players set @a[score_myScore=5] myScore 10
# You can create comments that will be compiled with the # symbol
say And much more!
```
