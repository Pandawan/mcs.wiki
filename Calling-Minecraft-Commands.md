**This is subject to change as this feature is not yet available!**

# Introduction
To call Minecraft commands such as `say`, `tellraw` or `testfor`, MCS formats those into JavaScript-like functions. Most commands which are available on [this page](http://minecraft.gamepedia.com/Commands) will work using the following format.

# Format
```javascript
[command name]([parameters])
```
Parameters are separated by commas (`,`) and their order is the same as the original command.

# Examples
```javascript
// say Hello World
say("Hello World")

// tellraw @a[score_hello=1] {"text": "Hello World"}
tellraw(@a[score_hello=1], {"text": "Hello World"})
```