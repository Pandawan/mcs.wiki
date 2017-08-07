# Introduction
Evaluation Blocks (or eval blocks) are used to execute Minecraft Script code inside a string.

# Usage
Put your code to be executed between two \` (grave accents) inside your string. *You will most likely want to return a value from your eval block for a value to appear instead of the eval block.*

Example:
```javascript
var $evaledString = "The number is `return 5`";

// $evaledString will be
"The number is 5"

// You can do more complex strings like this
var $name = "John";

var $anotherString = "Hello, my name is `return $name`, how are you?";

say $anotherString;

// Will become
say Hello, my name is John, how are you?
```

You can include more than one statement inside an eval block, but they will have to be separated by semicolons (`;`).
