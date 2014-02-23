This page gives an overview of the compiler's code.

Note: this may be a bit outdated.

## Specs

You can run all the specs with:

``` bash
bin/crystal --run spec/all_spec.cr
```

This will take somewhere around a minute or 2 to run.

You can run an individual spec with:

``` bash
bin/crystal --run spec/std/string_spec.cr
```

These will generally take less than 1 second to run.

## Recompiling

To recompile the compiler:

``` bash
bin/crystal src/compiler/crystal.cr -o deps/crystal 
```

## Ruby and Crystal

The main compiler was originally implemented in Ruby, but has now been ported to self-hosting Crystal.

## Directory structure

Each directory serves a purpose:

* **bin**: contains three Bash scripts
  * crystal: wrapper script to launch the platform specific main compiler 
  * icr: (interactive crystal), a toy [REPL](http://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop) (currently not available)
  * release: a release script that builds and releases crystal for all platforms
* **src/compiler**: the code for the main compiler
* **src**: code for the standard library
* **samples**: some sample programs, like Fibonacci, Mandelbrot and a simple HTTP server
* **spec**: tests for the main compiler and standard library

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

The algorithm used is the [Cartesian Product Algorithm](http://www.daimi.au.dk/~madst/tool/tool2004/papers/cartesian.pdf) by Agesen.

Basically, you treat almost every AST node as a node in a directed graph.

Some nodes in this graph have an immutable type: literals, like 1, 2.3, 'x' and "hello" will get Int, Double, Char and String types respectively.

Variable assignments transfer the type of the value to the target.

```ruby
a = 1
```

"a" gets bound to the type of 1, which is Int.

If later "a" is assigned a different type, it will be bound to it, and the because it was previously bound to a different type it will now have the union of the two types.

```ruby
a = 1    # a : Int
a = 2.3  # a : Union[Int, Double]
```

"if" statements get bound to both the "then" and "else" parts, so for example:

```ruby
if true; 1; else; 2.3; end # Gets the type Union[Int, Double]
```

If any of the if branches is not present, Nil is used for the missing branch's type.

The most difficult and time consuming part is method calls. When you have something like this:

```ruby
def foo(x)
  x + 2
end

foo 1
foo 2.3
```

First, the "foo" method is looked up. In this example it will be found in the top-level scope. Then it will be instantiated for the types of the arguments.

In the first call, the definition of foo will be cloned, the "x" argument will get a type of Int and type inference will be applied to the def's body. In this body, the method Int#+ will have to be analysed with an Int argument. This will in turn create an instantiation and so on. Since Int#+(Int) gives back an Int, the type of that particular instantiation of "foo" will have the Int type. 

Method calls get bound to the arguments. If an argument's type changes, the method will be reinstantiated for that new type. For example:

```ruby
def foo(x)
  x + 2
end

a = 1
foo(a)
a = 'a'
```

First, "foo(a)" is instantiated for Int. Then, since "a" gets also a Char type, "foo(a)" will also be instantiated for Char. This will give a compile error because Char#+ does not exist.

(with SSA this particular case will probably not trigger an error, but for now it's not implemented).

Instantiating a method with many types for one argument is called multiple-dispatch, and is represented by the ```Dispatch``` ast node in the compiler.

If all instantiations for all of the arguments' types succeeds, the call's return type will be the union of all the return types of the individual instantiations.

### Type instantiation caching

To speed things up, duplicated method instantiation is avoided by using a cache.

Caching is easy for primitive types like Int or Double, but gets tricky when you use classes when instance variables can change type during the type inference phase. For this reason, the cache key used is the object ids of the arguments' types, and cached methods are stored in the receiver's type. An example:

```ruby
def foo(x)
  x + 2
end

foo 1   # Cache in the Program the method foo with Int argument type
foo 2   # Found in cache for Int
foo 2.3 # Cache in the Program the method foo with Double argument type
foo 3.4 # Found in cache for Float
```

Non-generic classes share the same class instantiation, so all instantiations of a non-generic class will have the same object id. On the other hand, each instantiation of a generic class will be different and will get a different object id. This is better seen in an example:

```ruby
class NonGeneric
  def initialize(x)
    @x = x
  end
end

generic class Generic
  def initialize(x)
    @x = x
  end
end

def foo(c)
  c.x
end

n = NonGeneric.new 1
m = NonGeneric.new 'a'

g = Generic.new 1
h = Generic.new 'a'

a = foo(n) # Caches by NonGeneric and bind to NonGeneric#@x's type (Union[Int, Char])
b = foo(m) # Found in cache

c = foo(g) # Caches by the first instantiation of Generic, gets bound to Generic#@x which is Int
d = foo(h) # Caches by the second instantiation of Generic, gets bound to Generic#@x which is Char
e = foo(g) # Found in cache
```

Note that in the last example "a" and "b" will have a Union[Int, Char] type, but "c" will have an Int type and "d" will have a Char type, because two different instantiations of Generic are found in the code.

In this way, the order of the algorithm is more or less bound to the number of instantiations found in the program multiplied by the number of method calls. This is why where there are many generic instantiations (Arrays and Hashes, for example) the compilation will get slower.

We still have to find a way to improve this. Using another, more efficient caching strategy is hard, but if you find one, let us know! :-)