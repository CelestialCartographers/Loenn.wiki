# Custom Form Fields
Loenn Supports the creation of custom form fields(which is what the fieldType controls in the fieldInformation) by placing them in the `ui/forms/fields` folder. Form fields allow you to control what kinds of inputs your forms can accept. You can use custom form fields to achieve two effects: (1) specific validation and (2) custom ui behaviour

Form Fields are fairly complex, so to demonstrate the usefulness I will go over creating a field that allows selecting a file or folder depending on what is passed in the FieldInformation. This will be based on a field used in [Loenn Project Manager](https://gamebanana.com/tools/13751), licensed under the MIT liscense

## Basic components
First off, we will create the boilerplate portion of the form
```lua
local directFilepathField = {}

directFilepathField.fieldType = "exampleMod.filePath" --This is the name that will be used in the fieldInformation to specify to use our form

directFilepathField._MT = {}
directFilepathField._MT.__index = {}

function directFilepathField._MT.__index:setValue(value)
    self.currentValue = value
end

function directFilepathField._MT.__index:getValue()
    return self.currentValue
end
```
Notice, we are using the `._MT`field. This means we are using a lua feature known as metatables, which allow "class" like behaviour in lua
## Validation
The next thing we need to do is specify a validator. For our case, the value should be a string and actually refer to a file or folder. Thus, we will add
`local filesystem = require("utils.filesystem")` to the top of our file. Then, we will add this to the bottom:
```lua
function directFilepathField._MT.__index:fieldValid()
    local value = self:getValue()
    return type(value) == "string" and (filesystem.isFile(value) or filesystem.isDirectory(value))
end
```
Note, a useful alternative pattern you may see would be something like
```lua
function exampleField._MT.__index:fieldValid()
    local value = self:getValue()
    return type(value) == "whatever" and self.validator(self:getValue())
end
```
Which allows using custom validators passed by the fieldInformation(they have to be assigned to self.validator in the getElement function, more on that latter)
## getElement function
This function will create the form element. To start with, we will need to add `local uiElements = require("ui.elements")` to the top of our file. Then, we will add this
```lua
function directFilepathField.getElement(name, value, options)
    local formField = {}

    local minWidth = options.minWidth or options.width or 160
    local maxWidth = options.maxWidth or options.width or 160

    local label = uiElements.label(options.displayName or name)
end
```
Note that the options field will contain everything from  the fieldInformation, and some other things like the tooltip, so it is very useful.

```lua
function directFilePathField.getElement(name,value,options)
    ...
    local label = uiElements.label(options.displayName or name)
    local button = uiElements.button("", buttonPressed):with({
        minWidth = minWidth,
        maxWidth = maxWidth
    })
end
```
Now, the second argument to uiElements.button is supposed to be a callback function that will be called when the button is pressed
