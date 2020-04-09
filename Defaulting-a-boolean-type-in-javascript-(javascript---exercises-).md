Defaulting a boolean type in javascript
------

[Problem?](#)

> The below js method `displaybool()` is expecting a boolean value and it will be eventually returned out. Someone else out from your team is using this method and you can't expect them to use this method properly. They might pass any type of parameter to this function or nothing at all. You need to refactor the method in such a way that the parameter value should be defaulted to false if the caller passes nothing or a non-boolean value

```javascript
function displaybool(a)
{    
    //write your code above
    return a;
}
```
[Solutions](#)

There are chances we may come across a situation where a function expects something critical for further processing. In this case most developers miss to handle a particular situation where the parameter is not supplied by the caller. In order to avoid exceptions in the code, normally to do is to default important parameters. There are many ways we could solve this problem


**1. *Using OR short circuiting combined with truthy-falsy check***
```javascript
function displaybool(a)
{    
    a = a|| false;
    return a;
}
```
**Test Cases**

```javascript
displaybool() // returns false
displaybool(true) // returns true
displaybool(false) // returns false
```
The above approach will work fine even if the caller doesn't wish to pass anything to the function. If passed it will use that value only too. Perfect huh?? But there is a catch in here. It will fail for the following tests though
```javascript
displaybool('random string') // returns "random string"
displaybool(123) // returns 123
displaybool([]) // returns []
```
The problem in here is we are validating the value of the parameter not the type. 

`a = a || false;`

The above statement can be verbally say like: If the value of `a` is falsy(null,undefined,'',0) then assign it with false or assign it with the value of the parameter `a`. So 'random string' is considered as truthy and will be assigned to the variable `a`. That is the reason while returning `a` it shows 'random string'. This is the same happening for rest of the test cases too


**2. *Type checking with OR short circuiting***
```javascript
function displaybool(a)
{    
    a= typeof a == 'boolean' ? a : false;
    return a;
}
```
**Test Cases**
```javascript
displaybool() // returns false
displaybool(true) // returns true
displaybool(false) // returns false
displaybool('random string') // returns false
displaybool(123) // returns false
displaybool([]) // returns false
```
Since javascript is a weakly typed language, this statement explicitly checks whether the received parameter is of the type `boolean`. If its not then it will assign `a` with false. If it is a boolean , then it reassign `a` with the exact value it holds

**3. *Type checking with Triple equals***

```javascript
function displaybool(a)
{    
    a= a === true;//The three equality operators are vital since it checks the datatype implicitly
    return a;
}
```

**Test Cases**
```javascript
displaybool() // returns false
displaybool(true) // returns true
displaybool(false) // returns false
displaybool('random string') // returns false
displaybool(123) // returns false
displaybool([]) // returns false
```

If the previous solution used explicit type checking, this one relied on implicit type checking. The only difference between them is the simplicity it offers. I suggest you use this one in every aforementioned scenarios

[Conclusion](#)

These three approaches behaves same for any types of parameter used in javascript. You can safely use the first solution when there is no parameter supplied or you are sure the parameter will be of the expected type. In all other cases you are required to use the latter

[Learn More](#)

* [Truthy and falsy](http://adripofjavascript.com/blog/drips/truthy-and-falsy-values-in-javascript.html)
* [Short Circuiting Evaluations](https://codeburst.io/javascript-what-is-short-circuit-evaluation-ff22b2f5608c)
* [Strict Equality Comparison](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Equality_comparisons_and_sameness)