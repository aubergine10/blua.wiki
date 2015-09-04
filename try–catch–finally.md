> The `try..catch..finally` pseudo-statement is modelled after [similar statements](https://en.wikipedia.org/wiki/Exception_handling_syntax) in other languages and encourages improved error handling in your scripts.

_Installation instructions are at the bottom of this page. This pseudo-statement is derived from [lua-error](https://github.com/dmccuskey/lua-error) which in turn was derived from a [gist](https://gist.github.com/cwarden/1207556)._

## Syntax

* The statement accepts up to three functions: `tryFn`, `catchFn` and `finallyFn`
* The `tryFn` is mandatory and is run as a protected call
* The `catchFn` is optional, and will only be called if `tryFn` errors
 * The error `msg` from `tryFn` is passed as single parameter to `catchFn`
* The `finallyFn` is optional, and if provided will be called last
* The `return` values of the last function will be returned to the calling script

```lua
-- verbose syntax
try {
  function() -- tryFn
  -- code to try
    return true, 'it worked!' -- status, msg in finallyFn
  end,

  catch {
    function( msg ) -- catchFn; msg = error message from tryFn
    -- handle error
    end
  },

  finally {
    function( status, msg ) -- finallyFn
    -- finalisation code
    end
  }
}

-- concise syntax
try {
    function()
    -- code to try
    end,

    catch( catchFn ),

    finally( finallyFn )
}

-- terse syntax
try( tryFn, catchFn, finallyFn )
```