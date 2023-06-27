Below is a list of all fields that an effect plugin may contain. Some fields may contain either values directly, or a function returning an equivalent value.

Almost all functions are optional and should only be used to overwrite default behaviour if necessary.

***

## Table of contents

- [The `effect` and `style` struct](#the-effect-and-style-structs)
- [The `style` struct](#the-style-struct)
- [General](#general)
- [Attribute Fields](#attribute-fields)

***

## The `effect` and `style` Structs

Some functions specified below make use of the `effect` object. It contains a few important fields:
- `_name:string`  
  The name of the effect.
- `_type:string`  
  The type of the object. This is always `"effect"` for custom effects.

Most functions make use of the `style` object. It is simply a table of objects specifying the current list of effects, applies, and parallaxes in the map. An apply is a struct with the `_type` field set to `"apply"`, and a parallax is a struct with the `_type` set to `"parallax"`.

## General

- `name:string`  
  The internal name of the effect as defined in the mod
- `canForeground:boolean`
  `canForeground(style):boolean`
  Allows the effect to be in the foreground if `true`.
- `canBackground:boolean`
  `canBackground(style):boolean`
  Allows the effect to be in the background if `true`.

## Attribute Fields

