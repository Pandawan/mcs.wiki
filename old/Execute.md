# Introduction
In Minecraft, the execute command allows you to run commands from a specific entity and position. MCS contains specific execute code blocks to encapsulate more than one command without having to copy paste your execute.

# Declaring an execute block
Execute blocks are declared very similarly to functions and require to be inside a function. To declare it, use the keyword `execute` followed by the 4 arguments of a normal execute (`entity selector`, `x`, `y`, `z`) and curly brackets `{ }`.
```javascript
execute @a ~ ~ ~ {

}
```


# Example
```javascript
function myFunction {
    execute @a ~ ~ ~ {
        say hello world
        say how are you
    }
}

// This will compile to 
execute @a ~ ~ ~ say hello world
execute @a ~ ~ ~ say how are you
```