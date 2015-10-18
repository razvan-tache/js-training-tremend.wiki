Usually a JavaScript program runs top down.

```javascript
// The program goes from top to down, first i = 5, then
var i = 5;
i++;
console.log(i); //6
```
As many other programming languages JavaScript has control structures, that modify the flow of the application.

### If statements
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

### While loops / do-while loops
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

### For loops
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
    console.log(person[x]);  // x : 'firstName', 'lastName', 'age'
}

// ES 6 introduces the for ... of:

for (var x of person) {
    console.log(x);  // x: 'Razvan', 'Tache', 22
}
```

### Break statements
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

### Continue statements
You can ignore a cycle in a loop with the continue statement.

```javascript
for (var i = 0; i < 5; i++) {
    if (i == 3)
        continue;
        
    console.log(i); // will skip 3
}
```

### Variable scope
In JavaScript, scope is the set of variables, objects, and functions you have access to in a certain place.

JavaScript has function scope: The scope changes inside functions.

More about this in the functions chapter.