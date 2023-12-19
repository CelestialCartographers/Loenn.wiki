Lönn supports the creation of custom form fields(which is what the fieldType controls in the fieldInformation) by placing them in the `ui/forms/fields` folder. Form fields allow you to control what kinds of inputs your forms can accept. You can use custom form fields to achieve two effects: (1) specific validation and (2) integrating UI into forms

## Specific Validation
If you want to have reusable validation for a textbox input, you can use the following pattern:

```lua
local stringField = require("ui.forms.fields.string")

local exampleField = {} --usually this variable would be named for what kind of field it is.
--For example, string uses stringField and boolean uses booleanField
 
exampleField.fieldType = "modName.fieldName" --change this to use yourMod Name and fieldname. Should be unique

function exampleField.getElement(name, value, options)
    -- Add extra options and pass it onto string field

    --optional. Turns a string into the kind of value you want
    options.valueTransformer = function(s)
        --[your code here]
    end
    --optional. Should reverse options.valueTransformer
    options.displayTransformer = function(v)
        --[your code here]
    end
    --Takes the output of value transformer and returns a truthy value when the value is valid
    --If used with the options parameter in fieldInformation, v is the provided value instead
    options.validator = function(v)
        --[your code here]
    end

    return stringField.getElement(name, value, options)
end

return exampleField
```
Note that the options parameter is a table containing everything in the fieldInformation but the fieldType, which allows you to parameterize the behavior of your form

For example, a field that validates something is a valid filename might look something like
```lua
local stringField = require("ui.forms.fields.string")

-- A field for valid file names on windows(also should work on mac and linux, though is needlessly restrictive)
local fileName = {}
 
fileName.fieldType = "loennProjectManager.fileName"
--we all love windows so much. The following filenames are illegal to use on windows(with or without an extension, case doesn't matter)
local reserved = {"CON", "PRN", "AUX", "NUL", "COM0",
    "COM1", "COM2", "COM3", "COM4", "COM5", "COM6", "COM7",
    "COM8", "COM9", "LPT0", "LPT1", "LPT2", "LPT3", "LPT4", "LPT5", "LPT6", "LPT7", "LPT8", "LPT9"}
local whitelist="[a-zA-Z0-9%-_ ]+" -- should be fine for all POSIX compliant filesystems and windows
function fileName.getElement(name, value, options)
    -- remove leading/trailing spaces
    options.valueTransformer = function(s)
        return s:match( "^%s*(.-)%s*$" )
    end
    options.validator = function(v)
        --allow the user to configure weather they handle ""
        if #v==0 then return options.allowEmpty end
        --make sure we aren't using a reserved windows filename
        for i,s in ipairs(reserved) do
            if s==string.upper(v) then return false end
        end
        --check to make sure the filename only uses safe characters
        local i,j,_= string.find(v,whitelist)
        --also, starting a filename with a - is illegal
        return i==1 and j==#v and string.sub(v,1,1)~="-"
    end

    return stringField.getElement(name, value, options)
end

return fileName
```
## Integrating UI and advanced forms
This is where the documentation for writing advanced forms should go, once anyone feels like writing it. Doing this is significantly more complicated and may require [Custom UI Elements](https://github.com/CelestialCartographers/Loenn/wiki/Custom-UI-elements). For now, you're on your own. If you are planning on doing this, you probably know what you are doing anyway. Refer to the source code for examples.