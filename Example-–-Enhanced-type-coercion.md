> The `setup()` method allows you to create powerful coercion logic for your object types...

### Ponder it...

We'll extend on the `point` type we were using on the main [newtype](newtype) tutorial.

What sort of things would represent coercible point values?

* topoint() -- maybe use [the defaults we defined](newtype#extending-the-library) in the `point` library?
* topoint( 1, 2 )
* topoint{ 3, 4 }
* topoint{ x = 5, y = 6 }

### Code it...

```lua
function topoint:setup( x, y )
  local lx, tx, ty = type(x), type(x, true), type(y, true)

  if tx == 'point' then
    return x

  elseif (tx == ty) and (lx == 'number' or lx == 'nil') then
    return {
      x = x or point.default.x, -- defaults we defined earlier
      y = y or point.default.y
    }

  elseif lx == 'table' then

    if #x == 2 then
      x, y = tonumber(x[1]), tonumber(x[2])
      if not x or not y then return nil end
      return { x = x, y = y}

    else if x.x and x.y then
      x, y = tonumber(x.x), tonumber(x.y)
      if not x or not y then return nil end
      return { x = x, y = y}

    end

  end

end
```

### Test it...

```lua
print( topoint() ) -- (1, 1)
point.default.y = 3
print( topoint() ) -- (1, 3)

p = topoint(3, 5)
print( p ) -- (3, 5)
print( topoint( p ) ) -- (3, 5)

print( topoint{4, 5} ) -- (4, 5)
print( topoint{4, 5, 6} ) -- nil
print( topoint{'a', 'b'} ) -- nil

t1 = { x = 2, y = 9 }
t2 = { a = 2, b = 9 }
t3 = { x = p, y = t }

print( t1, t2, t3 ) -- (2, 9)  nil  nil

print( topoint( 1, 'fish' ) ) -- nil
print( topoint( 'fish' ) ) -- nil
```

### But, wait...

Didn't we also create a [`rect` subclass](newtype#subtypes-and-inheritance) in the main tutorial?

Let's do some testing...

```lua
r = torect( 1, 2, 3, 4 )
print( r ) -- '(1, 2)[3 x 4]'

p = topoint( r )
print( p ) -- '(1, 2)'
```

The `topoint:setup()` saw that `r` is a `table` and that it had `x` and `y` properties so it was able to coerce it to a `point`.

What happens if there's something wrong with the `x` or `y` properties when defining a `rect`?

```lua
r = torect( a, 2, 3, 4 ) -- `a` is undefined == `nil`
-- error: input:3: attempt to index a nil value (local 'obj')
```

So what happened there? Well, `point:setup()` couldn't coerce the `x` and `y` parameters so returned `nil` to `rect:setup()` ...which promptly tried to set `w` and `h` properties on it. We'll need to update `rect:setup()` to handle that scenario:

```lua
function torect:setup(x, y, w, h)
  local obj = topoint:setup( x, y )
  if not obj then return nil end --> bail out if `topoint:setup()` failed
  obj.w, obj.h = w or 0, h or 0
  return obj
end
```