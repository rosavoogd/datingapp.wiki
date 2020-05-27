# Higher Order Functions

Size involves complexity and confuses programmers. 
Abstractions hide these complex details and give us the ability to look at problems in a higher level. 

Higher order functions are functions that operate on other functions.
A higher-order function is a function that takes a function as an argument or returns a function.

### Functions are regular values.
* We can have functions that create new functions. 
* Functions that change other functions. 
* Write functions that provide new types of control flow.

> Haverbeke, M. (z.d.). Higher-Order Functions :: Eloquent JavaScript. Geraadpleegd op 26 mei 2020, van https://eloquentjavascript.net/05_higher_order.html
>  

Using Higher-order Functions is functional programming this means less bugs and is easier to reason about.

## Fun Fun Function

In JavaScript functions are values, you can create an anonymous function and assign it to a variable. Or pass it into other functions (HOF)
This is good for composition and allows us to compose small functions into big functions.

### Filter(); transforms an array into a smaller array

**Array:**
```
var animals = [
{ name: ‘fluffy’, species: ‘dog’ },
{ name: ‘kit’, species: ‘cat’ },
{ name: ‘blub’, species: ‘fish’ },
{ name: ‘carrie’, species: ‘cat’ },
{ name: ‘dennis’, species: ‘dog’ }
]
```


**For Loop:**
```
var dogs = []
for (var i = 0; I < animals.length; i++){
   if (animals [i].species === ‘dog’)
        dogs.push(animals[i])
}
```

**Filter function instead of the above for loop:**
```
var dogs = animals.filter(function(animal) {
    return animal.species === ‘dog'
)}
```

Less code because we're writing less code and less logic.
The for loop is handled inside the filter function. So, the filter function is just one line of logic. The callback function and filter function are slotted into each other, they are composable.

> Fun Fun Function. (2015a). Higher-order functions - Part 1 of Functional Programming in JavaScript [Videobestand]. YouTube. Geraadpleegd van https://www.youtube.com/watch?v=BMUiFMZr7vk

 
### Map();  will take an array and will make an array with the same length but with each individual item.

**Array:**
```
var animals = [
{ name: ‘fluffy’, species: ‘dog’ },
{ name: ‘kit’, species: ‘cat’ },
{ name: ‘blub’, species: ‘fish’ },
{ name: ‘carrie’, species: ‘cat’ },
{ name: ‘dennis’, species: ‘dog’ }
]
```

Map goes through an array and transforms the objects. 
We want an array with only the names of the animals. 

**For loop:**
```
var names = []
for (var i = 0; I < animals.length; i++) {
   names.push(animals[i].name)
}
Console.log(names)
```

*Map function instead of for loop:*
```
var names = animals.map(function(animal) {
return animal.name
})
Console.log(names)
```

Map function expects the callback to return any object, you can use it to create completely new objects (adding which species is the animal):
```
var names = animals.map(function(animal) {
return animal.name + ‘ is a ‘ + animal.species
})
Console.log(names)
```

Short code is good, cause less code almost always means less bugs.


> Fun Fun Function. (2015a). Map - Part 2 of Functional Programming in JavaScript [Videobestand]. YouTube. Geraadpleegd van https://www.youtube.com/watch?v=bCqtb-Z5YGQ
>  

### Reduce(); is the multitool of list transformation for any list/array transformation
```
**Array:**
var orders = [
{ amount: 250 },
{ amount: 20 },
{ amount: 150 },
{ amount: 350 }
]
```

**For loop:**
```
var totalAmount = 0
for (var I = 0 < orders.length; i++){
totalAmount += orders[i].amount
}
```

**Reduce function:**
```
var totalAmount = orders.reduce(function(sum, order){
return sum + order.amount
},0)
```

> Fun Fun Function. (2015). Reduce basics - Part 3 of Functional Programming in JavaScript [Videobestand]. YouTube. Geraadpleegd van https://www.youtube.com/watch?v=Wl98eZpkp-c

