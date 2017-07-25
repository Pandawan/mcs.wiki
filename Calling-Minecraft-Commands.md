# Introduction
To call Minecraft commands such as `say`, `tellraw` or `testfor`, you can simply write them as you would in a normal mcfunction file (don't include the `/`). You can include variables anywhere in them, they will be converted when compiled.

# Example
```javascript
// Regular command
tellraw @a {"text":"HelloWorld"}

// With variables
var message = HelloWorld
var tellrawMsg = {"text":"$message"}

tellraw @a $tellrawMsg

```