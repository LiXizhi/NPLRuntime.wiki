# NPL Basic Concept

This section provides a more detailed description to NPL's language feature.

## What NPL is Not
* `meta programming` is a technique to translate text code from first domain to second one, and then compile second one and execute. It is common for some library to use this technique to provide a more concise way of coding with the library. Examples:
   * `qt.io` in C++
   * `php` which pre-process code-mixed hyper text into complete programming code.
   * `Scala` to 'Java'
   * `CoffeeScript` to `Javascript`
* NPL is NOT `meta programming`. But [[NPL web server|WebServer]] library use a similar technique to make coding server web pages that generate HTML5/javascript on the client more easily.  
* NPL is not syntactic sugar or meta-programming for concurrent programming library. It is the programmer's job to write or use libraries that support concurrent programming, rather than introducing some non-intuitive syntax to the language itself. 
