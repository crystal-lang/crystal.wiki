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

## Checking for var, or nil?, automatically tells the compiler the var is not nil

```ruby
b = ...
if b
  x = b.foo
end
```

If invoking "foo" on "b" does not return nil, then x shouldn't be nil. But currently it is, if b is nil (because nil defines "method_missing" that raises and always returns nil).

The compiler should understand these constructs. Maybe that way we can remove the method_missing from nil and make the code free from NPEs.