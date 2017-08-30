## Luarocks install
The recommended way of installing OBEY is through LuaRocks.

```shell
luarocks install obey
```

There are a few reasons for this:

* LuaRocks adds OBEY to your path so that you can access it through the console.
* It sets up the `package.path` so that OBEY knows where its source code is.
* Plugins are just rocks, and are easily installed with LuaRocks.
* The path to the plugins is also set up by LuaRocks so that OBEY can access them.
* Simplicity!

## Luarocks make

If you want to install a fork of this repository which isn't in LuaRocks, you can clone the repository in your computer:

```shell
git clone git@github.com:Positive07/obey.git
```

> Be sure to download the correct fork (since `git@github.com:Positive07/obey.git` is the `master` repository)

Go to the `obey` folder and run

```shell
luarocks make obey-x.x.x-x.rockspec
```

Where the `obey-x.x.x-x.rockspec` is the actual name of the rockspec file in the obey folder.

## Install script

If you don't want to use LuaRocks (which you should), there is an alternative install script, but this is not supported by this package.

> This means that if you have problems with OBEY and you used this alternative to install it, then you should check if the issue persists after installing OBEY using LuaRocks, since it may be the install script fault.
>
> Please know that you can still report issues that only appear when using the install script, but it will be marked as `invalid:install-script`, and will have less priority... I'll still try to fix it though.

Now that you have been warned, you can use the following steps:

Clone the repository in your computer using:

```shell
git clone git@github.com:Positive07/obey.git
```

Download the `install.lua` script found in [this Gist](https://gist.github.com/Positive07/84935cf72652a6ce3c0faa178ea0ea99) and drop it next to the `obey-x.x.x-x.rockspec` file.

Open your terminal in that same path and execute the following command:

```shell
lua install.lua "absolute:/path to/where/you/want/to/install/obey"
```

After that, you should add your `absolute:/path to/where/you/want/to/install/obey` to your `PATH` variable (this step is OS dependant and there are good tutorials on the internet if you don't know how to do it)