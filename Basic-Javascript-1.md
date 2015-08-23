# Javascript: From 0 to Hero-ish 1

## I. Introduction

### 1. What is javascript?
Javascript is a programming language used mostly on the front-end of applications. Javascript can be interpreted by browsers.
### 2. Why we use Javascript?
* It's fast
* It's easy to use and easy to learn
* Allows DOM Manipulation
* It is a scripting language at the browser lever
* Support for javascript is easy to find.

### 3. How can it help the frontend?
Understanding javascript as a front-end developer would provide an aditional layer of knowledge at the client level. It will enhance your front-end skills and your thinking to better match the one of the backend developer.

### 4. Examples:
This isn't a "much ado about nothing type of course", at the end of the training you should be capable of building simple js applications and libraries, reading what other persons have written, and also understand the source code of some libraries as Jquery.

Examples of projects built with javascript:
* [Schachenmayr Sock configurator](http://de.schachenmayr.com/tips-tricks/regia-interaktiver-sockenlehrgang);
* [Simple slot game](http://jsfiddle.net/redddragon/xtqqu9fc/);
* [Conways Game of life](http://jsfiddle.net/redddragon/shdwa9eq/);

You will build some of these projects.

### 5. Getting started
For this training we're gonna use jsfiddle, so hop on jsfiddle.net and sign up for an account.

## II. Variables
### 1. What is a variable?
A variable is a container for some value. It's like a box of matches with a piece of info inside it. You can replace the piece of info inside with another, you can use it when you need it, and etc.

The transfer of information in most programming languages is by variables.
```javascript
// The declaration of a String variable called name
var name;
```
### 2. Introduction to dynamic types
Javascript is a loosely typed language. This basically means that javascript doesn't care about what kind of information does the variable contains until runtime.
Basically you don't need to tell javascript what type of variable are you using. It is smart enough to compute that itself.

```C
/*
In c programming language (which is a Strong Typed language) you must specify the type of variable. This means that the respective variable will only contain that type of information.

Basically the matchbox called 'message' can only contain 'strings' and not numbers or other types of data.
*/
    
    // The variable message is of type String and contains the String "hi"
    String message = "Hi";
    
    // The variable year is of type integer and contains the value 2015
    int year = 2015;
    
    // The variable price is of type floating point number and contains the value 5.5
    float price = 5.5;
```

```javascript
/*
    Javascript just doesn't care yet. You are not constrained in specifying the type.
*/
    var message = "Hi";
    var year = 2015;
    var price = 5.5;
```

### 3. Variable types
#### a. Numeric
The numeric data type contains all the numeric type:
```javascript
    var a = 5; // integers
    var b = 5.5; // floats
```
#### b. String
This is the data-type used for strings. You can use single or double quotation marks for declaring strings;
```javascript
    var a = '5'; // the string '5'
    var b = 'Some text';
    var c = "I'm using double quotation marks";
```

#### c. Booleans
A bool is a variable that contains True or False. That's it, only 2 values: True(not 0) or False(0, empty, null);

```javascript
    var trueValue = false;
    var falseValue = true;
```

#### d. Arrays
If a variable is a container for data, an array is a container(enumeration) for variables/data.

```javascript
    // this is how you declare an empty array, the short version;
    var myArr = [];
    // this is how you declare an empty array, the verbose way;
    var myArr = new Array();
    // declaration and asignation of array
    var myArr = [1, "I am awesome", "ish", true];
    // As you can see, an array may contain all types of data.
```

You can access an element by using the index of the element. In programming the index starts from 0.
```javascript
    /*
    prints in the console the value of the first item in myArr
    */
    console.log(myArr[0]);
    /*
    changes the last element of myArr to false
    */
    myArr[myArr.length - 1] = false;
    /*
    adds a new element at the end of the array
    */
    myArr[myArr.length] = 5;
    
    // Fun moment: write in the console : myArr[myArr.length + 2] = 5;
```
More with array soon.

#### e. Objects
If a variable is a container for data and an array is a container(enumeration) for variables/data, then an Object is a container of data.

```javascript
    // this is an object
    var me = {
        firstName: "Razvan Mihai", // this is a property
        lastName: "Tache",
        age: 30
    };
    
    console.log(me.firstName); // accesing a property
    console.log(me['firstName']); // another way of accesing a property
```

#### f. Undefined
In JavaScript, a variable without a value, has the value undefined.

```javascript
    /*
    This is an undefined variable. The default type of a variable is undefined.
    */
    var name;
    
    var city = ""; // this is an empty var, not an undefined var
    var arr = []; // same
    var obj = {}; // same
```

#### g. Null
In JavaScript null is "nothing". It is supposed to be something that doesn't exist, but in this language, null has the type of an object.

```javascript
    var person = null; // this variable has the value of null and the type of object
```

#### h. Null vs undefined
The type of undefined is undefined | The type of null is object

```javascript
/*
    == checks if the value is the same ignoring the type
    === checks if the value and the type are the same
    5 == '5' => true
    5 === '5' => false
*/
null == undefined // return true
null === undefined // return false
```

#### i. The typeof operator
The typeof operator is an unary operator which return the type of the used variable
```javascript
    typeof 'Razvan' // string
    typeof 5 // number
    typeof 5.5 // number
    typeof true // boolean
    typeof [] // object
    typeof {} // object
    typeof undefined // undefined
    typeof null // object
```

## 3. Operators
### Mathematical
```javascript
    var a = 5;
    var b = 5;
    
    console.log(a + b); // 10
    console.log(a - b); // 0
    console.log(a * b); // 25
    console.log(a / b); // 1
    console.log(a % b); // 0
```
### Boolean
```javascript
    /*
        || - logical AND - true if both true
        && - logical OR -  true if one true
        ! - logical not - true if false
        == equal - true if both equal
        === identical - true if both identical
        !== not equal - true if not equal
        !=== not identical - true if not identic
    */
    
    console.log(true && true); // true
    console.log(true && false); // false
    console.log(false && false); // false
    
    console.log(true || true); // true
    console.log(true || false); // true
    console.log(false || false); // false
    
    console.log(!false); // true
    console.log(!true); // false
    
    console.log(5 == '5'); // true
    console.log(5 === '5'); //false
```
Important notion:

    && - if first is false, it doesn't bother evaluating the second param
    || - if first is true, it doesn't bother evaluating the second param

### Assignment:
```javascript
    // give var a the value 5
    var a = 5;
    
    //give var a the value of a + 5
    var b = a + 5;
    // give var b the value of a + 5 - shorthand
    var c += a;
```

### Increment/decrement operators:
Increment = increase the size by 1.

Decrement = decrease the size by 1.

The increment/decrement operator is represented by a ++/-- before or after the variable to be incremented.

```javascript
    var a = 5;
    a++; // value is now 6
    ++a; // value is now 7
    a--; // value is now 6;
    --a; // value is now 5
```

The difference between ++a and a++ is that the prefixed form first increments the value and then uses it, and the postfixed form first uses the value and then increments it..

## 4. Program flow

Usually a JavaScript program runs top down.

```javascript
// The program goes from top to down, first i = 5, then
var i = 5;
i++;
console.log(i); //6
```
As many other programming languages JavaScript has control structures, that modify the flow of the application.

### a. If statements
An if-else statement allows you to take decision based on the state of the current data.

```javascript
/**
* A simple program that flips a coin and writes to console heads or tail.
*
* Math.random() - returns a random value between 0 and 1(exclusive)
* Math.floor() - returns the largest integer less than or equal to a given number
**/
var flip = Math.floor(Math.random() * 10) + 1;
if (flip > 5) {
   console.log("Tails");
} else {
   console.log("Heads");
}
```

### b. While loops / do-while loops
In a program you can execute a piece of code multiple times.
Lets try to count from 1 to 5 in 3 different ways;

```javascript
/**
* The no looping way:
**/
console.log(1);
console.log(2);
console.log(3);
console.log(4);
console.log(5);

/**
* Using a while loop
**/

var i = 1;
while (i <= 5) {
   console.log("Counting" + i);
   i++;
}

/**
* The ugly brother of the while loop: do while
**/
var i = 1;
do {
    console.log("Counting" + i);
    i++;
} while (i <= 5);
// There are problems with this code, can you identify what?
// Hint: what if i starts as 6.
```

### c. For loops
The most common looping construct is the 'for' one.

At the core the for loop is similar to a while loop. A for loop has 3 sections:
1. The initialization zone: sets a variable before the loop starts (var i = 1)
2. The condition zone: defines the condition for the loop to run (i <= 5)
3. The modification zone: increases a value (i++) each time the code block in the loop has been executed;

```javascript
for (var i = 1; i <= 5; i++) {
    console.log("Counting" + i);
}
```
Some/all zones can be empty:

```javascript
/**
* An example without the declaring zone
**/
var i = 1;
for (; i <= 5; i++) {
    console.log("Counting" + i);
} 
```

```javascript
/**
* An example without the condtional zone
**/
for (var i = 1;; i++) {
    console.log("Counting" + i);
    if (i > 5) 
        break;
} 
```

```javascript
/**
* An example without the modification zone
**/
for (var i = 1; i <= 5;) {
    console.log("Counting" + i);
    i++;
} 
```

```javascript
/**
* An example without all the zone
**/
var i = 1;
for (;;) {
    console.log("Counting" + i);
    i++;
    if (i > 5)
        break;
} 
```

Another cousin of the for loop is the for in loop that allows you to iterate over an object properties.
```javascript
var person = {
    firstName:"Razvan", 
    lastName:"Tache",
    age:22
}; 

for (var x in person) {
    console.log(person[x]);
}
```

### d. Break statements
You can exit the first available loop with a break command

```javascript
for (var i = 0; i < 5; i++) {
    var j = 0;
    while (true) {
        j ++;
        if (j == 1) {
            break; // exists the while;
        }
    }
}
```

### e. Continue statements
You can ignore a cycle in a loop with the continue statement.

```javascript
for (var i = 0; i < 5; i++) {
    if (i == 3)
        continue;
        
    console.log(i); // will skip 3
}
```

### f. Variable scope
In JavaScript, scope is the set of variables, objects, and functions you have access to in a certain place.

JavaScript has function scope: The scope changes inside functions.

More about this in the functions chapter.