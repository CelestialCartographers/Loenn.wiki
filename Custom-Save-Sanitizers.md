Save sanitizers are pieces of code that run when a map is saved, for example the dependency check is a save sanitizer.

The fundamental structure of a save sanitizer is as follows
```lua
local sanitizer={}
--optional, runs before the file is saved
--filename: string, the absolute path to the bin file
--state: table, the loaded state of the map being saved
sanitizer.beforeSave(filename,state)
  --your code here
end
--optional, runs after the file is saved
--filename: string, the absolute path to the bin file
--state: table, the loaded state of the map being saved
sanitizer.afterSave(filename,state)
  --your code here
end
return sanitizer
```

## Notes
- Extra data can be attached to a save sanitizer, so long as it doesn't conflict with the above. For example, a sanitizer could have a `disabledFor` field used to ignore certain files
- One method of triggering a UI interruption from a save sanitizer is using events. For example
```lua
local sceneHandler = require("scene_handler")

local sanitizer={}
function sanitizer.beforeSave(filename,state)
  sceneHandler.sendEvent("UniqueNameEvent",filename)
end
return sanitizer
```
Will Send an event called "UniqueNameEvent". More on events is covered in [**Custom Windows**](Custom-Windows). For an example, see [Loenn Project Manager's event handler](https://github.com/gregovin/LoennProjectManager/blob/main/Loenn/ui/windows/lpmEventHandler.lua)