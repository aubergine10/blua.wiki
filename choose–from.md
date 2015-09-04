> The `choose` pseudo-statement similar to the `switch..case` statements found in many other languages. The main difference is that `choose` doesn't automatically 'fall-through' to subsequent options (so `break` statements are not required).

*Installation instructions are at the bottom of this page. Alternates to this library can be found on the [Lua-users wiki](http://lua-users.org/wiki/SwitchStatement).*

## Syntax

* `choice`, which can be any type, is matched with an `option` to return its `value`
 * If the `value` is a function, it will be called (`settings` change this behaviour)
* `option` and `value` can be any non-`nil` type (tables, numbers, functions, etc.)
 * `Nil` can be used as a placeholder for `nil` in `option` and `value` expressions
* `result` will be expression list if single choice, or nested table if multiple choice

```lua
result = choose(choice, ...) {
    [ option  ] = value ;
    -- ...
    [ Default ] = value ; --> if no `option` matches `choice`
    [   Nil   ] = value ; --> if `choice` is `nil`
}

result = choose(choice, ...) {
    option , next  ; --> fall-through
    option , value ; --> will terminate here
    Default, value ;
      Nil  , value ;
    [next] = next  ; --> token (required)
}

result = choose(choice, ...):from(options, settings, ...)

result = choose.from(choices, options, settings, ...)
```

## Basic use

If the `choice` matches an `[ option ]`, the corresponding `value` will be chosen.

```lua
choose "xyzzy" {
    [  "bar"  ] = print ;
    [ "xyzzy" ] = function(choice) print(choice..": Nothing happens.") end ;
    [  true   ] = false ;
    [  "42"   ] = "This is the answer."
    [   42    ] = "Unfortunately, no one knows what the question is." ;
    [ Default ] = "I have no idea what I am doing!" ;
    [   Nil   ] = error ;
}
```

The structure that contains the options and their values is just a normal table - all normal table conventions apply within that structure (including the use of semicolons as an alternative to comma delimiters).

Note: If the choice isn't a string, enclose it in (parentheses):

```lua
choose (true) {
    --snip--
}
```

### Function options

Functions will be called if the choice matches the associated option.

```lua
choose( "foo" ) {
    [ "foo" ] = function(choice) print( choice .. "bar" ) end ;
    --snip--
}
```

*There are additional parameters (discussed in later sections) depending on how you use the `choose` statement.*

You can also use references to existing functions:

```lua
local function foo(choice) print( choice .. "bar" ) end ;

choose( "foo" ) {
    [ "foo" ] = foo ;
    --snip--
}
```

Functions can provide return values, which can be collected by the calling script:

```lua
local a, b = choose( "foo" ) {
    [ "foo" ] = function( choice ) return 1, 2 end ;
    --snip--
}

-- a == 1, b == 2
```

*Note: Values with a `__call()` metamethod will **not** be treated as function options. To alter this behaviour, see "Callable or not?" section later in this guide*.

### Primitive options

If the value associated with an option is *not* a function, then it will be returned as a result should the option be matched to a choice.

```lua
local result = choose( "bar" ) {
    [ "bar" ] = "emporium of fine ales" ;
    --snip--
}

-- result == "emporium of fine ales"
```

### Default option

You can provide a default option that will be used if none of the other options match your choice.

```lua
choose( "spiderman" ) {
    [ "aquaman" ] = "How can Aquaman control whales? Whales are mammals." ;
    [  Default  ] = "Some other superhero" ;
}
```

In the example above, there are no options matching the choice of `"spiderman"`, so the `Default` option will be used instead.

### Nil option

If a `choice` is not specified in the `choose` statement, or the value of `choice` equates to `nil`, the statement will automatically match to the `Default` option (if present).

If you would like to handle the `nil` scenario separately, you can specify a `Nil` (*with an uppercase "N"*) option:

```lua
local superhero; -- oops, forgot to assign a value! superhero == nil

local result = choose( superhero ) {
    [ "aquaman" ] = "How can Aquaman control whales? Whales are mammals." ;
    [  Default  ] = "Some other superhero" ;
    [    Nil    ] = "These are not the droids you are looking for" ;
}

-- result == "These are not the droids you are looking for"
```

## Advanced Use

There are some additional ways to use the `choose` statement...

### Fall-through options

If you want to use fall-through options, you'll have to use a *numerically ordered table* (because Lua doesn't maintain order of named references, and we need to know the order to determine which option is 'next'):

```lua
choose( "human" ) {
    "human"  ,  next ;
    "ebola"  ,  next ;
    "virus"  ,  function( ... ) return ... end ;

    [ next ] = next ; -- you also need to add this to define the token
}
```

If an option is chosen that has a value `next` (or whatever value you define as the token) then the value of the subsequent option will be chosen instead.

The option `"human"` will be matched, causing the next option (`"ebola"`) to be matched, which in turn causes the next option (`"virus"`) to be matched.

If the matched option is a function, it will receive a second parameter (actually, the second parameter is always there; we just didn't mention it until now for sake of brevity):

```lua
function( choice, option ) --[[ do stuff ]] end
```

The first parameter, `choice`, is the choice specified in the `choose` statement. In the example above, it will have a value of `"human"`.

The second parameter, `option`, is the option that was eventually matched to invoke the function. In the example above, it will have a value of `"virus"`.

### Cached options

In the examples shown so far, we've defined a table and functions as part of the `choose` statement. While this approach is convenient, it is not efficient; every time the statement is used additional RAM allocation and closures will be generated, impairing performance of your script.

To avoid this issue you can define the options table (and, if applicable, its functions) separately and then pass it in to the choose statement using the `:from()` method like this:

```lua
local myOptions = {
    [ "aquaman" ] = "How can Aquaman control whales? Whales are mammals." ;
    [  Default  ] = "Some other superhero" ;
    [    Nil    ] = "These are not the droids you are looking for" ;
}

-- some time later...
function whatever(choice)
  return choose( choice ) : from( myOptions );
end
```

### Callable or not?

By default, when the `choose` statement matches a function option it will call the function and use its return value as the choice result. You can change this behaviour by passing in a settings table.

```lua
choose( choice ) : from( myOptions, mySettings );
```

If you don't specify any settings, the default settings will be used:

```lua
{ functions = true, metacall = false }
```

The properties of the settings table are:

* `functions` – option values of type `"function"` ("function options")
* `metacall` – option values with a `__call()` metamethod

The boolean property value determines what will happen to the associated option type:

* `true` – call the `function` or `__call()` metamethod (as applicable) and use its return value as the option result
* `false` (or `nil`) – treat the option value as a primitive and use it as the option result

For example, if you wanted `choose` to return functions rather than calling them, you could do this:

```lua
local mySettings = { functions = false, metacall = false }

local myFunctions = {
    [ "foo" ] = function() print("foo") end ;
    [ "bar" ] = function() print("bar") end ;
    -- snip --
}

local fn = choose( "foo" ) : from( myFunctions, mySettings );

fn() -- "foo"
```

### Function parameters

A side-effect of defining the options table separately is that functions won't have access to the scope from which the `choose` statement is called.

To overcome this you can use pass one or more additional parameters to functions:

```lua
local myOptions = {
    [ "foo" ] = function(choice,option,suffix) print(choice..suffix) end ;
    -- snip --
}

-- some time later...
function whatever()
    local suffix = "bar";
    choose( "foo" ) : from( myOptions, nil, suffix ); -- "foobar"
end
```

*Note: The `nil` in the example is just to skip over the callable settings parameter (it will use default settings).*

### Multiple choices

You can perform multiple choices simply by passing additional parameters to the `choose` statement, for example:

```lua
choose( choice1, choice2, ... ) { --[[ options list ]] }

-- or, preferred...

choose( choice1, choice2, ...) : from( myOptions )
```

Because there are now multiple results, and function options might provide multiple return values, the results are packed in to a nested array. 

```lua
local results = choose( choice1, choice2, ... ) : from( myOptions );

-- get array of results for choice2:
local choice2results = results[2];

-- iterate all results for all choices:
for choiceNum, choiceResults in ipairs(results) do
   -- remember that choiceResults is a table...
   -- containing numerically indexed return values
   for resultNum, resultValue in ipairs(choiceResults) do
      -- do stuff
   end
end
```

Multi-choice is most commonly used to trigger multiple functions rather than gather multiple results.

### Cached choices

Normally the options are static and the choices vary. However, if you have the opposite scenario it's possible to pass cached choices to the `choose` statement as follows:

```lua
local myChoices = { "first", "second" }

-- some time later...
function doStuff( someOptions, ... )
    choose.from( myChoices, someOptions, mySettings, ... );
end

-- send some options...
doStuff {
    [ "first"  ] = function() print "1" end ;
    [ "second" ] = function() print "2" end ;
}

-- Output:
-- "1"
-- "2"
```

## Examples

### Choose library based on Lua version

```lua
local lib = choose(_VERSION) {
    "Lua 5.3" , next, --> fall-through to 5.2
    "Lua 5.2" , "my_lib_52";
    "Lua 5.1" , "my_lib_51";

     Default  , function(ver) error(ver..' not supported',2) end;

     [ next ] = next;
}

lib = require lib
```

### Handling UI events in Corona

```lua
local scenes = {}

scenes.mainmenu = { 
    [ "play"  ] = function()
                      director:changeScene( "levelselect", "fade" )
                  end;
    [ "instr" ] = function()
                      director:changeScene( "instructions", "fade" )
                  end;
    [ "cred"  ] = function()
                      director:changeScene( "credits", "fade" )
                  end;
    [ Default ] = function(event)
                      print( "Button is undefined (default)!" )
                  end;
}
scenes.levelselect = {
    --snip--
}
scenes.instructions = {
    --snip--
}
scenes.credits = {
    --snip--
}

function buttonHandler( event )
    if event.phase == "release" then
        -- get name of current scene
        local currentScene = composer.getSceneName( "current" );
        -- choose relevant action to perform
        choose( event.id ):from( scenes[currentScene] );
    end
end
```

## Installation

(Lua Rock not yet published.)

Manual installation:

> Download `blua/choose.lua`, and its dependency `blua/utils.lua`, and place in your project path. Then include in your project as follows:

```lua
local choose = require 'blua.choose'

choose "hello" {
    [ "hello" ] = function(choice) print(choice.."world") end ;
}
```

If you want to use the `Nil` and `Default` options it's worth exposing them globally:

```lua
_G.Nil, _G.Default = choose.Nil, choose.Default
```

### Environment

To use `choose` you'll need Lua 5.1 or above, and the environment that blua is loaded into must expose the following native Lua functions: `assert`, `ipairs`, `next`, `select`, `setmetatable` and `table.unpack` (or `unpack` if using Lua 5.1).