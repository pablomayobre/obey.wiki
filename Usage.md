## `commands.lua`

First you will need to write a `commands.lua` file.

There are no rules about the contents of this file, you may do anything you please inside of it.

The only requirement is that you return a table with methods, so for example:
```lua
local commands = {} --This is the table

commands.example = function () --This is a method
  print('example')
end

commands.hello = function (args) --Another one
  print('Hello '..args.args[1]..'!')
end

return commands --And finally return the table
```

## Console

Once you have your `commands.lua` file, fire up your console (all of them should work).

On the console you can write `obey`, followed by the command to execute, and its arguments.

So for the above `commands.lua` file, the possible commands are `example` and `hello`.

```
$> obey example
example

$> obey hello world
Hello world!
```

OBEY takes the first argument passed to it as a command name, and searches inside of the table returned by `commands.lua` for a matching key, once the item is found, the function is called with the [Parsed Arguments](https://github.com/Positive07/obey/wiki/Parsed-Arguments#parsed-arguments) as the only argument

## Built-in commands

OBEY comes with 3 basic commands:

### `--version` or `-v`

Displays the version of the currently installed OBEY

```
$> obey --version
OBEY v0.0.1
```

### `--list` or `-l`

Shows all the available commands in the `commands.lua` found in the current directory

```
$> obey --list
Available commands:
  $> obey example
  $> obey hello
```

### `--help` or `-h`

Displays usage information for OBEY

```
$> obey --help
OBEY - v0.0.1
A simple and configurable task automation tool.

Usage:
obey (-h | --help)
> Display this usage message

obey (-v | --version)
> Prints the currently installed version of OBEY

obey (-l | --list)
> Shows a list of available commands in the current directory.

obey [command] [arguments]
> If the current directory has a command.lua and the file returns a table with
  commands, you can use OBEY to run any such command.

Example 'command.lua':
return {
  example = function ()
    print('Hello World!')
  end
}

--obey example
--Prints: Hello World!

Links:
OBEY on Github: https://github.com/Positive07/obey
Documentation: https://positive07.github.com/obey
```
