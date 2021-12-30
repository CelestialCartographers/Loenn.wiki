Lönn is written in [Lua](https://lua.org/) using the [LÖVE](https://love2d.org/) engine. Consequently, all Lönn plugins are written in Lua (specifically, Lua 5.1). Within a plugin, you have access to the Lua standard library, the functions provided by LÖVE and [Selene](https://github.com/Vexatos/Selene/tree/lua5.1), as well as a number of utility functions provided by Lönn itself in the `utils` package.

***

Lönn plugins are structured identically to any Lua library. A Lönn plugin is a file returning a table with all relevant fields and functions that Lönn can access.
```lua
local myobject = {}

return myobject
```