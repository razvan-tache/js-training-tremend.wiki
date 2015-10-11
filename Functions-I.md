# Functions

## Introduction

### The problem:

* Simillar problems/tasks have similar solution, therefore similar code.
* If a piece of code changes, and piece of code is used in different locations, all the locations are required to update that piece of code to the latest version
* Huge chunks of code require time to understand and are hard to maintain

Examples:
```javascript
function hello_world(name) {
    console.log("Hello " + name + "! Have a nice day!");
}

hello_world("Razvan");
```
### Definitions

A function is a programming language construct that executes code in a certain scope, separated from the parent scope.

A simpler definition would be: A function is a black box that provides a certain output for a certain input. As it happens in math, sometimes.

```javascript
function sum(a, b) {
    console.log("a + b = " + (a + b));

    return a + b;
}

sum(1, 2);
```

### The function literal

The function literal represents the whole function and is composed of:

1. The **'function'** keyword
2. The name of the function (optional)
3. The input parameters, which define the input of the function, and also the environment in which the function runs
4. The function body, which contains the code to execute
5. The return statement. This statements represents the output of the function

### Function body
The basic logic of a function is this:
* You may receive some parameters that define your environment
* Based on the environment the function executesc some code
* The function can exit at any point during it's execution by using return statements
* The function will exit when the final line inside is reached
* The function may return a value

##### Return statement
In programming there are 2 types of functions:
* The ones that do something and return a value/variable
* The ones that just do something 

```javascript
// Basic void function
function writeMyName(name) {
    console.log("Your name is" + name);
}

// A function that return something
function sum(a, b) {
    return sum(a + b);
}

// A function can return anything
function sum(a, b) {
    return {
        'a' : a,
        'b' : b,
        sum : a + b
    };
}
```

### Parameters

Parameters represent the initial state of the function. They may change during the code execution but not neccesarly.

#### Way of sending parameters:

Parameters can be passed by:
* Value - for primitives
* Refference - for objects (actually is a copy of the refference)

When a variable is passed by value, it means that within a function you can access an identically copy of the passed value.
eg.

When an object is passed by refference, it means that internally, a copy of the location is sent, and the function can access directly the same object passed as parameter.

```javascript
/*
* Example of sending parameters as value.
* 
* The function receives a copy of the variable 'a' and not the variable itself.
*/
function sum (a, b) {
    a = a + b; // in the function a becomes 3
    return a;
}

var a = 1;
var b = 2;
console.log(sum(a, b)); // 3
console.log(a); // a remains unchanged => a = 1
```

```javascript
/*
* Example of sending parameters through reference.
*
* The function receives access to the actual object sent.
*/

// We create an object called person.
var person = {
    name: "Razvan",
    age: 22
};

/**
 * Ages the given person with one year.
 *
 * @param someone
 *  A person with a name and an age.
 */
function ageOneYear(someone) {
    console.log("Inside the function: ");
    console.log("Happy birthday " + someone.name);
    someone.age++;
    console.log(someone);
}

console.log("The program begins");
console.log(person); // The person is the basic object, it has the age 22
console.log("Entering the function");
ageOneYear(person); // The person is aged one year
console.log("Exit the function");
console.log(person); // The person's age is now 23
```
#### Available parameters (access) inside a function

##### First hand parameters

First hand parameters are the ones that are obvious and appear in the function literal.
eg.

##### 'This' object/refference

'This' is the most important word in javascript, along with 'function'.

In the global execution context (outside of any function), this refers to the global object, whether in strict mode or not.

```javascript
/*
* Example taken from the Javascript documentation regarding 'this'
*/
console.log(this.document === document); // true

// In web browsers, the window object is also the global object:
console.log(this === window); // true

this.a = 37;
console.log(window.a); // 37
```

Inside a function, the value of this depends on how the function is called.

```javascript
function f1(){
  return this;
}

console.log(f1() === window); // global object

function f2(){
  "use strict"; // see strict mode
  return this;
}

console.log(f2() === undefined);
```

##### 'arguments' object

The 'arguments' object is a local variable available inside the called function. It contains all sent paramenters in order.

```javascript
function sum() {
    console.log(arguments); // contains [1, 2, 3, 4, 5, 6];
    sum = 0;
    for (var i = 0;  i < arguments.length; i++) {
        sum += i;
    }
    return sum;
}

console.log(sum(1, 2, 3, 4, 5, 6));
```

##### Scope

One of the main questions in programming is "what can I access where?". This is called the scope of something. In javascript there is a global scope and a local scope.

Variables located in the global scope are available everywhere, while the ones in local scopes, are available just in that scope.

```javascript
var global_var = 1;
global_var_2 = 2;

function scopeTester() {
    local_var = 3;
    var local_var_2 = 4;

    console.log("Inner: ");
    console.log(global_var);  // 1
    console.log(global_var_2); // 2
    console.log(local_var); // 3
    console.log(local_var_2); // 4
}

scopeTester();

console.log("Outer: ");
console.log(global_var); // 1
console.log(global_var_2); // 2
console.log(local_var); // 3 
console.log(local_var_2); // 4 - Error variable not defined
```
#### Good practices
* Do not rely on global variables
* Do not assume you received what you wanted as a parameter
* Test your arguments

```javascript
/**
* Example : function sum should first verify that is dealing with 2 integers
**/
function sum(a, b) {
    if (typeof a === typeof b === 'number') {
        return a + b;
    } else {
        console.log("Invalid argument! Expected 2 numbers");
    }
}
```

### Annonymous functions
One of the most awesome features in javascript is that 'function' is actually a variable type. This means that you can assign a function to a variable or just plainly use it (the most common case). This function are usually called annonymous functions, because you don't need to name them.


```javascript
/**
 * Example 1: Assign an anonymous function to a variable.
 *
 * @param a
 * @param b
 * @returns {*}
 */
var sum = function(a, b) {
    return a + b;
};

console.log(sum(2, 5));

/**
 * Example 2: Write a function and use it on the fly.
 */
console.log(function(a, b) {
    return a + b;
}(2, 5));

/**
 * Example 3: Assign a function to an object property.
 *
 * @type {{sum: Function, prod: Function}}
 */
var a = {
    sum: sum, // this will assign the code of the function declared earlier earlier
    prod: function(a, b) {
        return a * b;
    }
};

console.log(a.sum(2, 5));
console.log(a.prod(2, 5));
```
#### Special topics
##### Recursion
A recursive function is a function that calls itself during execution.

```javascript
/**
 * Prints in the console the all the numbers from the received parameter to 0;
 *
 * @param n
 */
function countFromNumber(n) {
    if (n < 0) {
        return;
    }
    console.log(n);
    countFromNumber(n - 1);
}

countFromNumber(5);

/**
 * Return the sum from 1 to n;
 * 
 * @param n
 * @returns {*}
 */
function sumToNumber(n) {
    if (n == 0) {
        return 0;
    }

    return n + sumToNumber(n - 1);
}

console.log(sumToNumber(5));
```