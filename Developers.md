This page gives an overview of the compiler's code.

## Ruby and Crystal

The main compiler is currently implemented in Ruby. The reason behind this is that later it'll be easier to port it to Crystal because the languages are very similar (albeit not the same).

A new compiler is being written in Crystal but it is still in it's early stages of development.

## Directory structure

Each directory serves a purpose:

* **bin**: contains two Ruby executables
  * crystal: the main compiler
  * icr: (interactive crystal), a toy [REPL](http://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop)
* **bootstrap**: the code for the alternative compiler, written in Crystal (still in baby stage)
* **lib**: the code for the main compiler (written in Ruby)
* **samples**: some sample programs, like Fibonacci, Mandelbrot and a simple http server
* **spec**: tests for the main compiler
* **std**: the standard library 

## The phases

The compiler goes through 6 phases to compile a program:

1. Lexing
1. Parsing
1. Type inference
1. Fix empty types
1. Unification
1. Codegen

## Lexing

This is where [sequences of characters are converted to tokens](http://en.wikipedia.org/wiki/Lexical_analysis) (like "if", 123 and "+=").

This is done using regular expressions. This could be optimised, but for now it's enough (and it'll probably be gone once the compiler is fully [bootstrapped](http://en.wikipedia.org/wiki/Bootstrapping_(compilers))).

Files involved:

* [lexer.rb](https://github.com/manastech/crystal/blob/master/lib/crystal/lexer.rb)
* [token.rb](https://github.com/manastech/crystal/blob/master/lib/crystal/token.rb)

## Parsing

This is where tokens are grouped to form bigger expressions, like class declarations, if expressions and so on. Each of these is called an [AST](http://en.wikipedia.org/wiki/Abstract_syntax_tree) node.

No parser generator is used: it is written by hand. We believe Ruby is expressive enough to not have to use a parser generator.

Files involved:

* [parser.rb](https://github.com/manastech/crystal/blob/master/lib/crystal/parser.rb)
* [ast.rb](https://github.com/manastech/crystal/blob/master/lib/crystal/ast.rb)

## Type inference

This is where everything gets a type: class references are bound to class definitions, method calls are bound to method definitions and so on.