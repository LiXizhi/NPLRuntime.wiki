# NPL Basic Concept

This section provides a more detailed description to NPL's language feature.

## A Brief History of Computer Language
Computer programming language is essentially a language in itself, like English and Chinese; but it is mainly written by humans to instruct computers. Our current computers has its unique way to process language. In general, it is a kind of command-like IO system, with input and output. Any piece of code can always be statically mapped to nodes and connections, where each connection has a single-unique direction from output to input; when a computer executes the code, it moves data along those connections. This is similar to how our brain works by our biological neural network. The difference is that we do not know how, when and where data is passed along. Since parallelism in our brain can also be mapped to a certain kind of node-connection relationship; the only thing differs is computational speed. So when designing computer language, let us first take concurrent programming out, and focus on making it easier and efficient to create all kinds of nodes and connections, and passing data along the connections.

Let us list all major patterns: 
* Nearly all languages provides functions:
  * Functional language like `C` provides defining custom input/output patterns with functions. Let us regard `if,else,expressions`, etc as build-in functions.
* In some languages like `javascript`, function is first-class object, allowing one to create interesting node-connection patterns. 
* Some like `C++, java, php` supports object-oriented programming, which is essentially a filter-like input/output patterns, that moves data as a whole more easily. 
* Some is weakly typed like `javascript`, `python` allowing a node to accept input from more versatile input, at some expense. Some strongly-typed language like `C++` use template-programming to simulate this feature at the cost of more code generated.
* Some is statically scoped like `lua`, that automatically captured variables for any asynchronous callback, and some dynamically scoped language also simulates this feature with anonymous function and captures in some clumsy way like 'C#'.
* Some features establishing node and connections across multiple threads or computers on the network.

So what is the language that support all the above, while still maintaining high-performance? 
A close answer is `lua`; the complete answer is `NPL`.   

  
## What NPL is Not
* `meta programming` is a technique to translate text code from first domain to second one, and then compile second one and execute. It is common for some library to use this technique to provide a more concise way of coding with the library. Examples:
   * `qt.io` in C++
   * `php` which pre-process code-mixed hyper text into complete programming code.
   * `Scala` to 'Java'
   * `CoffeeScript` to `Javascript`
* NPL is NOT `meta programming`. But [[NPL web server|WebServer]] library use a similar technique to make coding server web pages that generate HTML5/javascript on the client more easily.  
* NPL is not syntactic sugar or meta-programming for concurrent programming library. It is the programmer's job to write or use libraries that support concurrent programming, rather than introducing some non-intuitive syntax to the language itself. 

## NPL Runtime Architecture

### Message Model

### Code Overview
This section helps you to understand the open source code of NPL.
