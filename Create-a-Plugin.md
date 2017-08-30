In order to create a Plugin you only need to provide an `obey.lua` file inside of your Package. This file should returns the complete plugin.

You should only note that the Plugin must be installed in the `package.path` otherwise you wouldn't be able to `require` this file.

Take into account that:
```lua
local plugin = obey.plugins.load('your-plugin-name')
-- is equivalent to
local plugin = require('your-plugin-name.obey')
```

So if you want people to use `your-plugin-name` to load your Plugin, then you should be able to require the `obey.lua` file using `require('your-plugin-name.obey')`

### Notes

* There is no limit on how many of these `obey.lua` files you can provide, you can provide more than one, in different directories.

* Your plugin also have access to the `obey` global variable.