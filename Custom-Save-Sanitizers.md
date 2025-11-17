Save sanitizers are pieces of code that run when a map is saved, for example the dependency check is a save sanitizer.

The fundamental structure of a save sanitizer is as follows

```lua
local sanitizer = {
}
function sanitizer.beforeSave(filename,state)
  -- your code here
end
```