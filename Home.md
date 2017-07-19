# Welcome to the Javascript-recursive-function- wiki!

Like many other programming languages, Javascript allows to code recursive functions.

A recursive function calls/iterates itself until it reaches a result.

A recursion should be used carefully, because it could exhaust system resources.

One of its use is for traversing the nodes of complex or non-linear data structures.

A code structure for a recursive function in Javascript could look like as follows:
```javascript
function recursiveFunction(anyNumber)
{
    if(anyNumber === 0)
    {
		
        console.log(anyNumber);
    }
    else
    { 
	console.log(anyNumber);
        recursiveFunction(--anyNumber);
    }
}

recursiveFunction(5);
```
The code above is decrementing a given number until it reaches _**0**_.

It is important to note that the following calling of a function in Javascript should not work:
```javascript
var f = function Any()
{
    alert("Hello");
}

//Shouldn´t work!
Any();

```

The code should look like as follows, if a call by name is wanted
```javascript
function Any()
{
    alert("Hello");
}

//Should work!
Any();
```

## Content
The user interaction part should look like the content as seen below by starting "**index.html**" in a web browser.


STILL IN WORK!!
