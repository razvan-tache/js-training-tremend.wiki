# Functions

## Introduction

### The problem:

* Simillar problems/tasks have similar solution, therefore similar code.
* If a piece of code changes, and piece of code is used in different locations, all the locations are required to update that piece of code to the latest version
* Huge chunks of code require time to understand and are hard to maintain

Examples:
@TODO add code example heres
### Definitions

A function is a programming language construct that executes code in a certain scope, separated from the parent scope.

A simpler definition would be: A function is a black box that provides a certain output for a certain input. As it happens in math, sometimes.

eg. a + b function

### The function literal

The function literal represents the whole function and is composed of:
1. The 'function' keyword @todo bold this
2. The name of the function (optional)
3. The input parameters, which define the input of the function, and also the environment in which the function runs
4. The function body, which contains the code to execute
5. The return statement. This statements represents the output of the function

Examples:
- function with no parameters
- function with no return value

### Parameters

Parameters represent the initial state of the function. They may change (@TODO check this) during the code execution but not neccesarly.

#### Way of sending parameters:

Parameters can be passed by:
* Value - for primitives
* Refference - for objects (actually is a copy of the refference)

When a variable is passed by value, it means that within a function you can access an identically copy of the passed value.
eg.

When an object is passed by refference, it means that internally, a copy of the location is sent, and the function can access directly the same object passed as parameter.
@TODO - Check this
@TODO - eg

#### Available parameters (access) inside a function

##### First hand parameters

First hand parameters are the ones that are obvious and appear in the function literal.
eg.

##### 'This' object/refference

'This' is the most important word in javascript, along with 'function'. 
##### 'arguments' array

##### The global (no - no) object

##### Scope

##### Good practices

#### Function body
// @TODO short story about how the body executes code

##### Return statement
// @TODO short story about the return statements and the void functions

#### Annonymous functions

#### Special topics
##### Recursion