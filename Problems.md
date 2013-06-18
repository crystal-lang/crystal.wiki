Language design problems we need to solve.

## Explicit typing

In some piece of code you are sure of the type of an expression but the compiler is not. You end up doing:

```ruby
foo = ...
if foo.is_a?(ExpectedType)
  # code
else
  # shouldn't reach this point... raise?
end
```

Maybe introduce explicit typing or type assertions like in Julia:

```ruby
foo :: ExpectedType = ...

# or...

foo = ...
assert foo.is_a?(ExpectedType)
```