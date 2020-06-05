# Closures Research

A closure is a JavaScript feature where an **inner function** has access to **outer function** variables. A closure has access to its own scope, to outer function variables and global variables. 

>Ram, P. (2019, 29 augustus). A simple guide to help you understand closures in JavaScript. Geraadpleegd op 5 juni 2020, van https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4

## What are scopes?
JavaScript variables can belong to two scopes, **Global** or **Local**. With closures you can make global variables local. 

In this example the variable is inside the function, this makes it a **local variable**.
```
function myFunction() {
  var a = 4;
  return a * a;
}
```
Local variables can only be used inside the function where it is defined. It is not accessible to other functions in the code. 

In this example the variable is outside the function, this makes it a **global variable**.
```
var a = 4;
function myFunction() {
  return a * a;
}
```
Global variables can be used by all of your code and be used by other functions. 

>Function Closures. (z.d.). Geraadpleegd op 5 juni 2020, van https://www.w3schools.com/js/js_function_closures.asp+

Now we know what scopes are, we can look at what it has to do with **closures**. 
Again: A closure has access to its own scope, to outer function variables and global variables. 
Which means that no matter what scope you put your variable or functions into, they can always be **declared outside the function** where it is called. It still has access. 

### For example: 
```
var me = “Rosa”;;
function greetMe() {
  console.log(‘Hello, + me)
}
greetMe()
```
Even though the variable me is declared outside the function where it is called, it still has access to the variable and is able to log Hello Rosa. Greet me has **access to the outer variable scope.** 
```
var me = “Rosa”;
function greetMe() {
  console.log(‘Hello, + me)
}
me = “Batman”
greetMe()
```
If you reassign ‘me’ with something else like Batman, it will take Batman. It will read whatever ‘me’ is last declared as from the outer scope. 

>Fun Fun Function. (2015a). Closures - Part 5 of Functional Programming in JavaScript [Videobestand]. YouTube. Geraadpleegd van https://www.youtube.com/watch?v=CQqwU2Ixu-U&t=333s
