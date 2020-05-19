# Desk Research - Linting 

## What is Linting?

Linting is the process of running a program that will analyse code for potential errors, bugs, stylistic errors and suspicious construct.
You can download a pre-existing Linter, but you can also make your own adjustments to these Linters, so your way of writing code becomes a standard. For example, if you like using double quotes you can tell the Linter to only allow double quotes as a valid way of writing strings. This way your code stays consistent. 

## Linting can help with:

* Flagging bugs from syntax errors
* Giving warnings when code may not be intuitive
* Providing best practice suggestions
* Keeping track of todo’s and fixme’s
* Keeping the code style consistent

## What are common tools for linting?
* ES Lint
* JS Lint
* JS Hint

After reading the ‘JavaScript Linting Tools Comparison’ article (Meghani,2017)  and looking the Linters up online on their websites I have decided to use ES Lint as my Linter.  
JS Lint was not user configurable which was something I wanted to try out. And it was also not compatible with ES6.
JS Hint did have all the things I would need but when looking at ES Lint, ES Lint had way more to offer and the cons weren’t really a problem for me. 

## Conclusion

With the information from the articles I read and my own intuition, I decided to go with ES Lint. I have installed it and already added some rules. 

### I have added these rules as a starter. 

 


The first rule “indent” enforces a consistent indentation style. 

`{`
    `"indent": ["error", 2]`
`}`

The second rule “quotes” only allows me to use double quotes for my strings.

`{`
    `"quotes": ["error", "double"]`
`}`

The third rule “semi” makes sure I always finish my code with a semi colon ;

`{`
    `"semi": ["error", "always"]`
`}`
        
       
  

## Sources used:

> Meghani, S. (2017, 24 juli). JavaScript Linting Tools Comparison. Geraadpleegd op 19 mei 2020, van https://codeburst.io/javascript-linting-tools-comparison-ebcb4aa23c49

> Dwyer, S. (2009, 22 april). Progressive Enhancement: What It Is, And How To Use It? Geraadpleegd op 7 mei 2020, van https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/

> JavaScript Linters. (2018, 28 september). Geraadpleegd op 19 mei 2020, van https://gomakethings.com/javascript-linters/
