Functional programming means programming with a distinction between pure code and impure code. Pure code has no side effects. 
Pure functions return a value solely based on what was passed into it. The idea behind it is that it will be a pure function if it always returns the same result if the same values are passed into it, and it doesn’t modify values outside of ts scope, that makes it independent from any state in the system.

Error messages are super important tools for debugging broken code. Javascript has many built in error messages, but you can also define your own errors in your programs
Javascript functions can throw errors. Throwing an Error is a great way to force developers to use a function correctly.

Nearly all objects in JavaScript are instances of Object which sits on the top of a prototype chain.
JavaScript objects are dynamic "bags" of properties (referred to as own properties). JavaScript objects have a link to a prototype object. When trying to access a property of an object, the property will not only be sought on the object but on the prototype of the object, the prototype of the prototype,
When a function is called as a method of an object, its this is set to the object the method is called on.

In the following example, when o.f() is invoked, inside the function this is bound to the o object.

Classes are in fact "special functions", and just as you can define function expressions and function declarations, the class syntax has two components: class expressions and class declaration
