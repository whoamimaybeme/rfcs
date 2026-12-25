# Support `__read` and `__write` metamethods

## Summary

`__read` on a metatable will be used when `self` is read from, and `__write` will be used when `self` is written to. `__read` and `__write` can be either be functions or tables.

## Motivation

`__index` and `__newindex` are helpful, however are tedious to work with when writing code that tries to modify the behavior of reading and writing properites that already exist. You would need to use your own functions outside of metatables or set up a hidden location to store your properties in order to actually achieve this.

These metamethods are also tediously hard to type correctly.

## Design

## __read

The read metamethod can come in a few different forms that all have useful functionality.

```luau
type tbl = setmetatable<{foo: number}, {
  __read: ((self: tbl, key: "foo" | "bar") -> (boolean, number))
}>
local tbl: tbl = setmetatable({ foo = 1 }, {
  __read = function(self, key)
    if key == "foo" then
      return false, nil
    elseif key == "bar" then
      return true, math.random(1, 20)
    else
      error("invalid property")
    end
  end
})
```

In this case, if the first part of the return is `false`, then the value returned when reading the table will be the actual value of the table. However if it is `true`, you also return the value that should be obtained when reading the table.
ill continue this later
