## Internal workings

As described in the [Usage](https://github.com/Positive07/obey/wiki/Usage) section, when you run `obey` in the command line, OBEY does the following:

* If the first argument is not one of the Built-in commands then
* It loads the [`commands.lua`](https://github.com/Positive07/obey/wiki/Usage#commandslua) file and gets the returned table (_Commands table_)
* It then uses the first argument as a key, and gets matching method from the _Commands table_ (_Command_)
* OBEY parses all the arguments that follow after and creates the Parsed Arguments table
* Then the _Command_ gets called with the Parsed Arguments as argument

## Parsed Arguments

This is the great part, OBEY parses the arguments so that you can easily create more complex command line utilities.

The table you get in your commands (`parsed`) has the following entries:

### `parsed.obey`

This are all the arguments that are used to execute OBEY, so the first one is Lua, then come a bunch of setup arguments that modify the `package.path` and whatnot, and the last one is the `obey` command.

### `parsed.app`

This is the name used to execute `obey`, if you change `obey` name to say `disobey` this entry will be `disobey` instead of `obey`. This entry is used in the `--help` and `--list` [Built-in commands](https://github.com/Positive07/obey/wiki/Usage#built-in-commands).

### `parsed.command`

This entry has the name of the command currently being executed. You probably don't need this but OBEY uses it to search inside the _Commands table_

### `parsed.args`

This are the RAW arguments passed to the command line so for example:

```
obey hello world --whatever -vhasd --something='hello' more
```

Then `parsed.args` would contain:
```lua
{
  [0] = "hello",
  [1] = "world",
  [2] = "--whatever",
  [3] = "-vhasd",
  [4] = "--something='hello'",
  [5] = "more"
}
```
### `parsed.flags`

This is the most complex part of the Parsed Arguments, and it's the most interesting one. OBEY parses some common argument types so that you don't have to.

**Named Argument**

Named arguments are preceded with `--` (double dashes), also they can be followed with an assigned value
```
obey example --name="value"
obey example --name='value'
obey example --name"value"
obey example --name'value'
```

```lua
parsed.flags = {
  { type="Named Argument", name="name", value="value" }
}
```

**Short flag**

A short flag is preceded with a `-` (single dash), and can be followed with an assigned value.

They are more complex than named arguments, they have positional and repetition values so:

```
obey example -vhhhva="hello"
```

```lua
parsed.flags = {
  {
    type = "Short Flag",
    complete_flag = "vhhhva",
    order = {"v", "h", "h", "h", "v", "a"},
    flags = {v=2, h=3, a=1},
    value = "hello"
  }
}
```

**Argument**

This are the most common case, anything that isn't a Named Argument or a Short Flag is just an Argument, so they only have a value.

```
obey hello world
```

```lua
parsed.flags = {
  { type="Argument", value="world" }
}
```