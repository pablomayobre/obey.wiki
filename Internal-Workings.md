To begin to explain how to use OBEY, I recommend you to get familiar on how it works internally. This section offers a simple explanation on how it all works (the source code is nice too if you want to check it out).

> Note that after reading this section the next step would be the [_Usage_](https://github.com/Positive07/obey/wiki/Usage)

When you execute `obey` in the command line, OBEY does the following:

* First it parses all the arguments into a [_Parsed Arguments_](https://github.com/Positive07/obey/wiki/Parsed-Arguments) object (`parsed`).
* Then uses the [`parsed.type`](https://github.com/Positive07/obey/wiki/Parsed-Arguments#parsedtype) entry to see if it should run a [_Built-in command_](https://github.com/Positive07/obey/wiki/Usage#built-in-commands) or an _Order_
* If it is a Built-in command then the command is executed and OBEY terminates.
* Otherwise, OBEY loads [`commands.lua`](https://github.com/Positive07/obey/wiki/Usage#commandslua) and gets the returned table (`commands`)
* Then it searches for an entry in the `commands` table which matches the key [`parsed.order`](https://github.com/Positive07/obey/wiki/Parsed-Arguments#parsedorder) this method is the `order` to execute.
* The `order` is then called with `parsed` as the only argument.