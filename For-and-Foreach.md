# Introduction
For and Foreach loops allow you to repeat similar commands very easily. `for` loops give you more control over how to loop, while `foreach` is faster and easier to use.

# For Loops
For loops have a very specific way of implementation. They have to hold three statements inside their parentheses (`(` and `)`). The first statement is a variable declaration, the second is a condition to test (which should return true until you want the loop to stop) and the third is a modification of your variable which is executed each time after the code block has been executed.

Example:
```javascript
// Instead of doing
say 1;
say 2;
say 3;
say 4;
say 5;

// You can do this
// Create a var $i with value 0; Continue looping as long as $i is under 6; increment $i by 1
for (var $i = 0; $i < 6; $i = $i + 1) {
	say $i;
};
```

# Foreach Loops
Foreach loops are more simple than for loops, they allow you to loop for every value inside an array. A built-in range() [macro](https://github.com/PandawanFr/mcs/wiki/Macros) was made available to loop over a range of numbers without the complexity of a for loop.

Example:
```javascript
// Instead of doing
say 1;
say 2;
say 3;
say 4;
say 5;

// You can do this
foreach (var $i in range(0, 5)) {
	// Where $i is the element inside the array returned by range(0,5)
	say $i;
};

// FURTHERMORE

var $myArray = [1, 3, 5, 7, 9];

// You can also loop through arrays
foreach (var $i in $myArray) {
	// This will become say 1, say 3, say 5, say 7, say 9
	say $i;
};
```

# Range()
The built-in `range()` macro has one required parameter and two optional ones, it returns an array of numbers.

Example:
```javascript
// With only one parameter (end)
var $range1 = range(5);
// Will become [1, 2, 3, 4, 5]

// With two parameters (start, end)
var $range2 = range(0, 5);
// Will become [0, 1, 2, 3, 4, 5]

// With three parameters (start, end, step)
var $range3 = range(0, 5, 0.5);
// Will become [0, 0.5, 1, 1.5, 2, 2.5, 3, 3.5, 4, 4.5, 5]
```
