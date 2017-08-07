# Introduction
Minecraft Data Packs (as well as current function packs) require a namespace for your function (when calling a function you do `function namespace:functionName`). You can also create folders and sub-folders to group your functions together (`function namespace:folder/functionName`). Because of this, Minecraft Script allows to declare one namespace (defaults to `_namespace`) as well as multiple groups.

# Namespace
To declare a namespace, add a `@!namespace: YOUR VALUE` before any function is declared (usually at the top of your file).

Example:
```javascript
// This is valid
@!namespace: myNamespace

// Rest of your code here...
```
```javascript
function myFunction {
	say hey;
}
// This is not valid
@!namespace: something
```

# Groups
If you want to create folders inside your pack, you can use the `group` block. Use it just like a function but with the `group` keyword instead.

Example:
```javascript
group myGroup {
	function myFunction1 {
		say 1;
	};

	function myFunction2 {
		say 2;
	};
};

// This will create two functions inside the myGroup folder
// /myGroup/myFunction1 AND /myGroup/myFunction2
```
