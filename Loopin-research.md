# Looping research

Loops offer a way to do something repeatedly. Its designed to make things in your code act multiple times until something usually turns false and the loop terminates itself. 

## There are multiple statements for loops in JavaScript:
* For 
* Do… while 
* While
* Labelled
* Break
* Continue
* For…in
* For…of

## For Statement:

For loops repeat themselves until a specified condition is equal to false.

```
for ([initialExpression]; [condition]; [incrementExpression])
  statement
```

The initialExpression is executed 
The condition is evaluated. If true the loop executes, if false the loop terminates.
If present the update expression incrementExpression is executed. 

## Do..while Statement:

A do…while statement repeats until a specified condition is equal to false.

```
do
  statement
while (condition);
```

the statement is always executed once before the condition is checked.
If it is true it executes again. When false it stops. 

## While Statement:

A while statement executes its statements as long as a specified condition is true. 

```
while (condition)
  statement
```

if the condition becomes false the statement within the loop stops executing and control passes to the statement following the loop.

##Labelled Statement:

A label provides a statement with a label that lets you refer to it elsewhere in your code. 

```
label :
   statement
```

##Break Statement:

Use break to terminate a loop, or  switch with a labelled statement. 

```
break;
break [label];
```

##Continue Statement:

This statement can be used to continue a while, do-while, for or label statement.

```
continue [label];
```

##For…in Statement:

This statement iterates a specified variable over all the properties of an not number object.

```
for (variable in object)
  statement
```

##For…of Statement:

This statement creates a loop iterating over objects (array, map, set, arguments etc.) 

```
for (variable of object)
  statement
```

>Loops and iteration. (2020, 30 januari). Geraadpleegd op 28 mei 2020, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration









