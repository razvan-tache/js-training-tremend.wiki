## II. Variables
### What is a variable?
A variable is a container for some value. It's like a box of matches with a piece of info inside it. You can replace the piece of info inside with another, you can use it when you need it, and etc.

The transfer of information in most programming languages is by variables.
```javascript
// The declaration of a String variable called name
var name;

// ES 6 Compliant:
let name; // The var has limited scope in the block 
```
### Introduction to dynamic types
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

### Variable types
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