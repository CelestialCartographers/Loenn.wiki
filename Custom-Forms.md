Loenn Supports the creation of custom form fields(which is what the fieldType controls in the fieldInformation) by placing them in the `ui/forms/fields` folder. Form fields allow you to control what kinds of inputs your forms can accept. You can use custom form fields to achieve two effects: (1) specific validation and (2) integrating UI into forms

## Specific Validation
If you want to have reusable validation for a specific thing, you can use the following pattern:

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

## Integrating UI and advanced forms
This is where the documentation for writing advanced forms should go, once anyone feels like writing it. Doing this is significantly more complicated and may require [Custom UI Elements](https://github.com/CelestialCartographers/Loenn/wiki/Custom-UI-elements). For now, you're on your own. If you are planning on doing this, you probably know what you are doing anyway. Refer to the source code for examples.