Below is a list of all fields that an entity plugin may contain. Some fields may contain either values directly, or a function returning an equivalent value.

Almost all functions are optional and should only be used to overwrite default behaviour if necessary.

***

## Table of contents

- [The `entity` struct](#the-entity-struct)
- [General](#general)
- [Forms](#forms)
- [Rendering](#rendering)
- [Nodes](#nodes)
- [Selections](#selections)

***

## The `entity` Struct

Many functions specified below make use of the `entity` object. It contains a few important fields:
- `_name:string`  
  The name of the entity.
- `_id:integer`  
  The entity ID.
- `_type:string`  
  The type of the object. Is always `"entity"`.
- `nodes:table`  
  A table of nodes belonging to the entity. Each `node` is a coordinate table in pixels in the form of `{x = 8, y = 8}`.

In addition to these, the struct contains all data attributes defined in the placement used for the entity. Common fields are `x`, `y`, `width`, and `height`.

## General

- `name:string`  
The internal name of the entity as defined in the mod

- `placements:table`  
  A table containing placement information. May either contain the information directly, or multiple tables of placement information, in case there is a need for multiple placements for a single entity.  
Placement information consists of up to three fields:
  - `name:string`  
  The name of the placement. Used to look up human-readable text in the [language file](Language-File-Format).
  - `placementType:string`  
  May be `point`, `line`, or `rectangle`. Determines behaviour during placement. Will usually be guessed from other data.
  - `data::table`  
  Key-value pairs of entity attributes. Each key specifies an attribute name and its value determines the default value that that attribute will have upon placement.

- `nodeLimits:{min, max}`  
  `nodeLimits(room, entity):{min, max}`  
  A pair of integers specifying the minimum and maximum number of nodes that this entity can have. Defaults to {0,0}. If the maximum value is `-1`, there is no upper limit.

- `nodeVisibility:string`  
  `nodeVisibility(entity):string`  
  May be one of the strings `"never"`, `"selected"`, or `"always"`. Determines when the entity's nodes are to be rendered. Defaults to `"selected"`.  
  - `"never"` Nodes are never visible.
  - `"selected"` Nodes are visible when the entity is selected.
  - `"always"` Nodes are always visible.
- `nodeLineRenderType:string or false`  
  `nodeLineRenderType(entity):string or false`  
  May be `"line"`, `"fan"`, `"circle"`, or `false`. Determines how nodes are visually connected to the main entity. Defaults to `false`.
  - `"line"` Each node is visually connected to the previous and next node in the list, forming a line.
  - `"fan"` Each node is visually connected directly to the main entity.
  - `"circle"` Used with a single-noded entity. Node spans a circle around the main entity.
  - `false` Nodes are not visually connected to the main entity.
- `canResize:{boolean, boolean}`  
  `canResize(room, entity):{boolean, boolean}`  
  A pair of booleans determining whether the entity can be resized along its horizontal and vertical axis, respectively. Defaults to `true` on the first value if the entity's placement has width and on the second value if the entity's placement has height, `false` otherwise.
- `minimumSize:{integer, integer}`  
  `minimumSize(room, entity):{integer, integer}`  
  A pair of integers determining the minimum width and height in pixels that an entity may have. Defaults to `{8, 8}`.
- `maximumSize:{integer, integer}`  
  `maximumSize(room, entity):{integer, integer}`  
  A pair of integers determining the maximum width and height in pixels that an entity may have. Defaults to infinity (`{math.huge, math.huge}`).


## Forms

- `ignoredFields:table`  
  `ignoredFields(entity):table`  
  A list of entity attributes that should not be displayed in the properties menu.
- `fieldOrder:table`  
  `fieldOrder(entity):table`  
  A list of entity attributes specifying the order that these attributes will be displayed in in the properties menu. Any attribute not specified in this table will be added to the end of the menu in alphabetical order. Defaults to displaying `x`, `y`, `width` and `height` at the top.
- `fieldInformation:table`  
  `fieldInformation(entity):table`  
  Key-value pairs of entity attributes. Each key is an attribute name as specified in the placement `data` and its value is a table specifying additional metadata relevant for displaying the attribute's value.
  - `fieldType:string`  
    Determines the type of field used to display and validate the attribute. May be `"integer"`, `"color"`, `"boolean"`, `"number"`, or `"string"`. Only `"integer"` and `"color"` are usually useful as the other types will typically be guessed from the attribute's current value.
  - `minimumValue:number or integer`  
    Used with the `"integer"` and `"number"` field types. Determines the minimum allowed value for that attribute. Defaults to negative infinity (`-math.huge`)
  - `maximumValue:number or integer`  
    Used with the `"integer"` and `"number"` field types. Determines the minimum allowed value for that attribute. Defaults to positive infinity (`math.huge`)
  - `validator(string):boolean`  
    Used with the `"string"` field type. Returns `true` if the input string is valid for the attribute. Defaults to accepting any string.
  - `valueTransformer(string):string`  
    Used with the `"string"` field type. Converts the string from what is displayed in property field into the stored attribute data. Defaults to the identity.
  - `displayTransformer(string):string`  
    Used with the `"string"` field type. Converts the string from the the stored attribute data into a string used for display in the property field. Defaults to the identity.
  - `allowXNAColors:boolean`  
    Used with the `"color"` field type. Determines whether the color field can accept XNA Color names rather than only numerical colors.

## Rendering



## Nodes



## Selections

- `selection(room, entity):rectangle, table of rectangles`  
  Used for fine control over selections. Returns the main selection rectangle and a table of all node selection rectangles. If no nodes are present, the second return value may be `nil` or an empty table. Often implemented using `utils.rectangle`. Defaults to `rectangle()` if defined, otherwise creates a rectangle based on entity width and height. If the entity has no width and height, the default rectangle will try to fully cover the drawable texture.
- `onNodeAdded(room, entity, node)`  
  Callback that is run whenever a new node is added to the entity. `node` is the node index.
- `nodeAdded(room, entity, node):boolean`  
  Overwrites node-adding behaviour. Allows manually modifying `entity.nodes`. `node` is the node index. Returns `true` if a node has been successfully added, `false` otherwise.
- `onDelete(room, entity, node)`  
  Callback that is run whenever an entity or node is deleted. `node` is the node index, an index of `0` means the entity itself.
- `delete(room, entity, node):boolean`  
  Overwrites deletion behaviour. `node` is the node index, an index of `0` means the entity itself. Returns `true` if the object has been successfully deleted, `false` otherwise.
- `onResize(room, entity, offsetX, offsetY, directionX, directionY)`  
  Callback that is run whenever an entity is being resized.
- `resize(room, entity, offsetX, offsetY, directionX, directionY):boolean`  
  Overwrites resizing behaviour. Returns `true` if any changes have been made, `false` otherwise.
- `updateResizeSelection(room, entity, node, selection, offsetX, offsetY, directionX, directionY)`  
  Overwrites resize selection update. Allows manually changing the selection rectangle after a resize. `node` is the node index, an index of `0` means the entity itself.
- `onMove(room, entity, node, offsetX, offsetY)`  
  Callback that is run whenever an entity or node is being moved. `node` is the node index, an index of `0` means the entity itself.
- `move(room, entity, node, offsetX, offsetY)`  
  Overwrites moving behaviour. Allows manually modifying entity or node coordinates on move. `node` is the node index, an index of `0` means the entity itself.
- `updateMoveSelection(room, entity, node, selection, offsetX, offsetY)`  
  Overwrites move selection update. Allows manually changing the selection rectangle after a move. `node` is the node index, an index of `0` means the entity itself.

