# Introduction
The MCS syntax is very similar to JavaScript, although it does contain a few quirks which might need some getting used to.

# New Lines
In MCS, line breaks (new lines or `\n`) are very important as they help to separate statements. 

If you wanted to create a basic function which would print "hello world". You would do:
```javascript
function hello {
    say("hello world")
}
```
On the other hand, doing this:
```javascript
function hello { say("hello world") }
```
would not compile correctly. New lines are very important and are required for your scripts to compile correctly.

**When using the `mcs` compiler, make sure that new lines are represented as `\n` or `\r\n`** 

# Comments
In MCS, comments can be formed using `//` or `#` at the start of a line. This only affects the start of a line because you might want to use those in your commands. Comments formed with `//` will not appear in the compiled function, while comments formed with `#` will.
```shell
# This is a function comment
```
```javascript
// This is an mcs comment
```



# Scope
In MCS, the scope of variables and functions is not dynamic. Variables and functions are only available if they were declared before it is called. Furthermore, they will only be available if they are in the same block, or parent block.
```javascript
// Incorrect block scope
function notInSameBlock {
    execute @a ~ ~ ~ {
        var hi = Hi
    }
    // This will throw an error variable not found
    $hi = 10

    // This will just print "$hi" 
    say $hi
}

// Incorrect declaration
function notDeclared {
    execute @a ~ ~ ~ {
        // This will throw an error variable not found
        $hi = 10

        var hi = 10
    }
}

// Correct
function hello {
    execute @a ~ ~ ~ {
        // Declare the variable
        var hello = Hello World

        // Use it
        $hello = 10
        say $hello
    }
}
```

# Semicolons
In most programming languages, statements end with a semicolon `;`. In MCS semicolons aren't needed, though you can still use them if you want, they will simply get removed when compiling. 
```javascript
function hello {
    var hello = 10;
}
```