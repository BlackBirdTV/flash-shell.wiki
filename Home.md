# Writing Commands
Commands for Flash are written in Lua. They are placed in `{executable path}/exts/{command name}.lua`. However, we're talking about bare Lua, no standard libraries available.

On your disposal, you have four globals:
`getArgs` : A function that returns a table containing all the args
`getFlags` : A function that returns a table containing all the flags
`argsLen` : A variable containing the amount of args
`flagsLen` : A variable containing the amount of flags

Tips:
Because you have no standard library, I recommend you manually keep track of your tables lengths.