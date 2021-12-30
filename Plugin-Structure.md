Lönn is written in [Lua](https://lua.org/) using the [LÖVE](https://love2d.org/) engine. Consequently, all Lönn plugins are written in Lua (specifically, Lua 5.1). Within a plugin, you have access to the Lua standard library, the functions provided by LÖVE and [Selene](https://github.com/Vexatos/Selene/tree/lua5.1), as well as a number of utility functions provided by Lönn itself in the `utils` package.

***

Lönn plugins are structured identically to any Lua library. A Lönn plugin is a file returning a table with all relevant fields and functions that Lönn can access.

```lua
local myobject = {}

return myobject
```

Lönn expects to find specific data in such a table, depending on the type of plugin that it is. All Lönn plugins must be placed in the `Lönn` (or `Loenn`) subdirectory of your mod. Inside, the subdirectory determines the type of plugin. Valid subdirectories are:
- `entities`
- `triggers`
- `lang`
- `libraries`
- `tools`
- `scenes`
- `ui/windows`
- `ui/forms/fields`

Among these, the `lang` directory is special as it contains your language files rather than Lönn plugins. Lönn will use the language file to make keys specified in your Lönn plugins more human-readable.

