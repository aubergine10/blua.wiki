
Blua modules can be loaded individually or in bulk.

```individual example```

```bulk example```

## Importing Exports

By default the features exported by the modules won't be propagated to your environment; they will remain in the package or module object you created with your `require` statement.

If desired you can import the Blua exports either in bulk (entire package or specific module) or just specific properties.

### Import entire package

The quickest way to import everything is to add the package to either `_G` or some other table, such as `_ENV`. This can be achieved in a most pleasing manner, for example...

```lua
_ENV = _ENV + require 'blua'
```

All _relevant_ Blua exports will now be living comfortably in `_ENV`. Some modules are a bit more choosey about who they sleep with. For example, `mixin` modules will only go with the relevant types...

### Import specific module

Importing a specific module is just as simple:

```lua
_ENV = _ENV + require 'blua.array' -- add array & toarray to _ENV

array = array + require 'blua.mixin_js' -- applies JS mixin to array type
```

### Import specific features

You can also import specific features to a specified target...

```lua
local libraries, coercers = {}, {}

local blua = require 'blua'

blua( libraries, 'object', 'table', 'array', 'set' )
blua( coercers, 'toobject', 'totable', 'toarray', 'toset' )

local myarray = coercers.toarray()
```

When adding specific features you can also choose different names for them...

```lua
local new = {}

local blua = require 'blua'

blua( new, 'totable > table', 'toarray > array' )

local myarray = new.array()
```

_Note that in the case of object types this can cause problems if you later want to create a subtype with `newclass`._