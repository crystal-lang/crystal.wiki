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

The compiler goes through 5 phases to compile a program:

1. Lexing
1. Parsing
1. Type inference
1. Fix empty types
1. Codegen

## Lexing

