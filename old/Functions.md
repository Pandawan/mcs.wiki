# Introduction
Functions are the most important feature of MCS, they are the ones who will contain all of your commands and logic. Functions work very similarly to JavaScript, except they do not contain parameters. They also help `mcs` decide what files to create; a function named `myFunction` would result in a file `myFunction.mcfunction`. 

**Parameter support might come in a future version**

# Declaring a function
To declare a function, you use the `function` keyword, followed by the function's `name` and curly brackets `{ }`.
```javascript
function myFunction {

}
```
You can add all your function and command logic inside the curly brackets `{ }`.

# Calling a function
You can call a function in two ways:
1. Using the appropriate `function()` call
2. Calling it through a regular command

Note that you can only call functions while inside of another function.

### 1. `function()` call
If you prefer the JavaScript syntax, you can call functions using their name, followed by parentheses `( )` like so:
```javascript
myFunction()
```

### 2. Regular command
If you prefer to use the regular Minecraft commands, you can call a function just like how you would in a `mcfunction`. (Don't forget to add a namespace).
```
function myFunction
```
