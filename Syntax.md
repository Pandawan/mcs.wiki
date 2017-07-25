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

# Semicolons
In most programming languages, statements end with a semicolon `;`. In MCS semicolons aren't needed, though you can still use them if you want, they will simply get removed when compiling. 
```javascript
function hello {
    say("hello world");
}
```