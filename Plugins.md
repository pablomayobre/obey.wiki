## Install plugins

There are various ways to search for OBEY plugins, the recommended one is to search Github using the query [`topic:obey`](https://github.com/search?utf8=%E2%9C%93&q=topic%3Aobey&type=).

Once you find a plugin, you can install it in your PC. Generally this is done using LuaRocks, but the only limitation is that the plugin must be in the `package.path`.

> For more information on what OBEY considers a Plugin read [_Create a Plugin_](https://github.com/Positive07/obey/wiki/Create-a-Plugin).

## Load plugins

Once you installed a plugin you can use it in your [`commands.lua`](https://github.com/Positive07/obey/wiki/Usage#commandslua) file by calling:

```lua
local plugin = obey.plugins.load 'your-plugin-name'
```

Internally this is pretty much equivalent to:

```lua
local plugin = require 'your-plugin-name.obey'
```

There are two main differences:

* OBEY safely requires the package, and if the package is not found, it raises an error saying that you should install said plugin.
* All plugins that have been loaded are stored and cached in the `obey.plugins.loaded` table.

## Available plugins

Currently there are none, but there will be!!