This are functions that work pretty much like `pcall` and `xpcall` but support arguments, complete error messages with stack tracebacks and even the ability to change the environment directly in the same function call.

### `obey.execute.protect(func)`

This function takes a function as first argument and returns a protected function.

When you call this protected function, and the function succeeds, it will return `true` followed by any other value returned by the original function.

If the function fails, it will return `false` followed by a complete error message and stack traceback.

### `obey.execute.setfenv(func, env)`

This is equivalent to Lua 5.1 `setfenv` but works in all the Lua versions.

### `obey.execute.getfenv(func)`

This is equivalent to Lua 5.1 `getfenv` but works in all the Lua versions.

### `obey.execute.call(env, func, ...)`

This function creates a protected function from the `func` argument, then sets it environment to `env` and after that calls it with the provided arguments `...`.

The function returns `true` and the returned values in case of success or `false` and the complete error message and stack traceback in case of failure
