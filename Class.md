

### Creating a class

```lua
Point, point = Class 'Point'

-- static methods
function Point:new( x, y )
  self.x = x or 0
  self.y = y or 0
end

-- instance methods
function point:say()
  print( self.x, self.y )
end
```

### Creating an instance

```lua
p = Point( 3, 5 )

p.new -- nil (static methods not propagated to instance)

p.say() -- 3  5

```



### Mixins

```lua
Point.implement( mixin )

Point.implement{
  -- table contents used as mixin
}
```