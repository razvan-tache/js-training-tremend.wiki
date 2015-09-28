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
        && - logical AND - true if both true
        || - logical OR -  true if one true
        ! - logical not - true if false
        == equal - true if both equal
        === identical - true if both identical
        != not equal - true if not equal
        !== not identical - true if not identical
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

The difference between ++a and a++ is that the prefixed form first increments the value and then uses it, and the postfixed form first uses the value and then increments it.

```javascript
    var a = 5;

    b = a++; // b = 5, a = 6 - first b takes the value of a, then a is incremented
    b = ++a; // b = 7, a = 7 - first a is incremented and then the value is passed to b
```