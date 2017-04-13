Metaprogramming in Crystal is not the same as in Ruby. The links on this page will hopefully provide some insight into those differences and how to overcome them.

## Differences between Ruby and Crystal

Ruby makes heavy use of `send`, `method_missing`, `instance_eval`, `class_eval`, `eval`, `define_method`, `remove_method`, and others for making code modifications at runtime. It also supports `include` and `extend` for adding modules to other modules to create new class or instance methods at runtime. Herein lies the biggest difference between the two languages: Crystal does not allow for runtime code generation. All Crystal code must be generated and compiled prior to executing the final binary.

Therefore, many of those mechanisms listed above do not even exist. Of the methods listed above, Crystal has some support only for `method_missing` via a macro facility. Read the official docs on macros to understand them, but note that the macro is used to define valid Crystal methods during the compile step, so all receivers and method names must be known ahead of time. You can't build a method name from a string or symbol and `send` it to a receiver; there is no support for `send` and the compile will fail.

Crystal does support `include` and `extend`. But all code included or extended must be valid Crystal to compile.

## How to Translate Some Ruby Tricks to Crystal

But all is not lost for the intrepid metaprogrammer! Crystal still has powerful facilities for compile-time code generation. We just need to adjust our Ruby techniques a bit to work under the Crystal environment.

### Overriding #new via `extend`
Sample code + explanation.

### Generating Methods via `method_missing` Macro
Sample code + explanation

### How to Mimic `send` Using `record`s and Generated Lookup Tables
Sample code + explanation

### General Resources
Ary Borenszweig (@asterite on gitter) gave a talk at a conference in 2016 covering macros. It can be [seen here](https://vimeo.com/190927958).