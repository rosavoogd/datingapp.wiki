# Scopes

JavaScript variables can belong to two scopes, **Global** or **Local**. With closures you can make global variables local. 

In this example the variable is inside the function, this makes it a **local variable**.
```js
function myFunction() {
  var a = 4;
  return a * a;
}
```
Local variables can only be used inside the function where it is defined. It is not accessible to other functions in the code. 

In this example the variable is outside the function, this makes it a **global variable**.
```js
var a = 4;
function myFunction() {
  return a * a;
}
```
Global variables can be used by all of your code and be used by other functions. 

>Function Closures. (z.d.). Geraadpleegd op 5 juni 2020, van https://www.w3schools.com/js/js_function_closures.asp+



# Context

## Context - .this

_.this()_ is a JavaScript keyword that refers to the object it belongs to. And in strict mode can 
be any value.

Window is a global object in the browser, so when you type _this_ in the console it returns the window object as seen below. 

![this](https://user-images.githubusercontent.com/60507750/84307105-b62d8980-ab5c-11ea-89a7-584d050b3c7e.png)

_this_ has different values depending on where it is used:

* In a method, _this_ refers to the owner object.
* Alone, _this_ refers to the global object.
* In a function, _this_ refers to the global object.
* In a function, in strict mode, _this_ is undefined.
* In an event, _this_ refers to the element that received the event.
* Methods like call(), and apply() can refer _this_ to any object.

### _this_ in a method

In an object method, _this_ refers to the method owner. 
```js
var person = {
  firstName: "Rosa",
  lastName : "Voogd",
  fullName : function() {
    return this.firstName + " " + this.lastName;
  }
};
```

In this example, _this_ represents the person object. The person object owns the fullName method. 
Rosa Voogd is returned. 

### _this_ alone

When used alone, the owner is the global object, here _this_ refers to the global object.
The global object is [object Window] in a browser window. 

```js
var x = this;
```

So _this_ refers to the window object : [object Window]

### _this_ in a function 

The owner of the function is the default binding for _this_. 
```js
function myFunction() {
  return this;
}
```
_this_ represents the object that owns myFunction, _this_ refers to the global object: 
[object Window] 

When you use strict mode, JavaScript does not allow default binding.
```js
"use strict";
function myFunction() {
  return this;
}
```
If you use _this_ in a function while in strict mode, you will get undefined back: undefined 


### _this_ in event handlers

In HTML event handlers, _this_ refers to the HTML element that received the event. 
```js
<button onclick="this.style.display='none'">
  Click to Remove Me!
</button>
```
When clicking on the button it will remove it. 

### Object method binding

In the examples above, _this_ is the person object that owns the myFunction method 
(owner of the funciton) 

```js
var person = {
  firstName  : "John",
  lastName   : "Doe",
  id         : 5566,
  myFunction : function() {
    return this;
  }
};
```
[object object]
```js
var person = {
  firstName: "John",
  lastName : "Doe",
  id       : 5566,
  fullName : function() {
    return this.firstName + " " + this.lastName;
  }
};
```
this.firstName means the firstName property of _this_ (person) object.

>Gupta, D. (2019, 6 januari). Understanding Javascript ‘this’ keyword (Context). Geraadpleegd op 10 juni 2020, van https://towardsdatascience.com/javascript-context-this-keyword-9a78a19d5786

>This. (2020, 2 juni). Geraadpleegd op 10 juni 2020, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this

>JavaScript this. (z.d.). Geraadpleegd op 10 juni 2020, van https://www.w3schools.com/js/js_this.asp

# Closure

A closure is a JavaScript feature where an **inner function** has access to **outer function** variables. A closure has access to its own scope, to outer function variables and global variables. 
Which means that no matter what scope you put your variable or functions into, they can always be **declared outside the function** where it is called. It still has access. 

### For example: 
```js
var me = “Rosa”;;
function greetMe() {
  console.log(‘Hello, + me)
}
greetMe()
```
Even though the variable me is declared outside the function where it is called, it still has access to the variable and is able to log Hello Rosa. 
Greet me has **access to the outer variable scope.** 
```js
var me = “Rosa”;
function greetMe() {
  console.log(‘Hello, + me)
}
me = “Batman”
greetMe()
```
If you reassign ‘me’ with something else like Batman, it will take Batman. It reads whatever ‘me’ is last declared as from the outer scope. 

>Ram, P. (2019, 29 augustus). A simple guide to help you understand closures in JavaScript. Geraadpleegd op 5 juni 2020, van https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4

>Fun Fun Function. (2015a). Closures - Part 5 of Functional Programming in JavaScript [Videobestand]. YouTube. Geraadpleegd van https://www.youtube.com/watch?v=CQqwU2Ixu-U&t=333s



# Hoisting

In JavaScript hoisting is the act where declarations are moved to the beginning of a scope. This means that you can use a function or variable before they are declared. You can declare it after it is used. 

For variables:
```js
example = 1
var = example;
```
is seen as
```js
var = example
example = 1;
```
For functions:
```js
hoist();

function hoist(){
console.log(“example”);
}
```

is seen as

```js
function hoist(){
console.log(“example”);
}

hoist();
```

This is a term I find very logical and have no problems understanding. 
Before compiling it it sends these things to the top. 
It means that you can also declare a function or variable after calling it as well as the normal/default way before calling it.  

> Hoisting. (2019, 23 maart). Geraadpleegd op 5 juni 2020, van https://developer.mozilla.org/nl/docs/Glossary/Hoisting


# Progressive Enhancement

## What is Progressive Enhancement, and how do you use it?

Progressive Enhancement(PE) is a method that allows web developers to build a rock-solid foundation for their website. And then adding enhancements to it to **improve experience**. 

PE forces you to plan out your project to be functional using only the basics of web technologies. 

_“Release early, release often.”_ With a strong foundation you’re able to release projects that work and then concentrate on adding enhancements at a more appropriate time. 

## How to use it

* Clean, semantic HTML
* CSS for visuals 
* JS for enhanced usability


> Dwyer, S. (2009, 22 april). Progressive Enhancement: What It Is, And How To Use It? Geraadpleegd op 7 mei 2020, van https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/




## What is Progressive Enhancement, and why it matters

The benefits of using Progressive Enhancement are that it allows everyone to access basic content and functionality of a website, with any browser, while also providing access to an enhanced version of the same website for those with more advanced software. 

It gives **basic user experience** and **cross compatibility** across browsers to **ensure stability.** 

### Core principles of PE:
* Basic content should be accessible to all web browsers
* Basic functionality should be accessible to all web browsers
* Semantic markup contains all content
* Enhanced layout is provided by externally linked CSS
* Enhanced behavior is provided by unobtrusive, externally linked JavaScript
* End-user web browser preferences are respected 

Have a goal where development should start with providing basic features before introducing complexity.

### Web fonts
System font should be used as the fallback to render content and can be changed to a fancier web font when they are loaded. 

### Initial HTML
Consider loading initial content from HTML to provide better UX rather than completely relying on scripts when they are yet to load. 

### Why PE?
* Strong foundation
* * You have the foundation to back your complex features to make sure they work.
* Stability
* * Setting up a project with frameworks and patching will not work for the long term. PE helps provide fallbacks and make sure you don’t heavily rely on only browser specific features.
* SEO and Accessibility
* * Pages built with PE make sure basic content is always accessible for the search engine and is ready to be indexed. 

## Conclusion

PE focuses on a **strong foundation** for your project. And helps you in the long run. It makes sure your user is able to experience at least basic functionality in the worst case also. 

> Dubey, P. (2018, 26 november). What is Progressive Enhancement, and why it matters. Geraadpleegd op 7 mei 2020, van https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/


