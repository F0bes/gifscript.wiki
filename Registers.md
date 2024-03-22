PRIM
---
#### Tokens:
- `prim`

#### Arguments:
none

#### Modifiers:
- Primitive Types (Only one active)
  - `point`
  - `line`
  - `linestrip`
  - `triangle`,`tri`
  - `trianglestrip`,`tristrip`
  - `trianglefan`,`trifan`
  - `sprite`,`rect`,`quad`
- General Modifiers
  - `gouraud` -> Gouraud Shading
  - `fogging`,`fog` -> Fogging Enable
  - `aa1` -> Anti Aliasing

RGBAQ
---
#### Tokens:
- `rgbaq`
- `rgba`

#### Arguments:
- `vec3` (R,G,B) -> Alpha is set to 0xff (may be changed to 0x7f in the future)  
- `vec4` (R,G,B,A)

#### Modifiers:  
none

XYZ2
---
#### Tokens:
- `xyz2`

#### Arguments:
- `vec3` (X,Y,Z)

#### Modifiers:
none

FOG
---
#### Tokens:
- `fog`

#### Arguments:
- `integer` (F)

#### Modifiers:
none

FOGCOL
---
#### Tokens:
- `fogcol`

#### Arguments:
- `vec3` (R,G,B)

#### Modifiers:
none

SCISSOR
---
#### Tokens:
- `scissor`

#### Arguments:
- `vec4` (SCAX0,SCAX1,SCAY0,SCAY1)

#### Modifiers:
none

SIGNAL
---
#### Tokens:
- `signal`

#### Arguments:
- `integer` (ID) <-- IDMASK is set to ~0
- `vec2` (ID,IDMSK)

#### Modifiers:
none

FINISH
---
#### Tokens:
- `finish`

#### Arguments:
- `integer` (IGNORED)
- TODO: `none`

#### Modifiers:
none

LABEL
---
#### Tokens:
- `label`

#### Arguments:
- `integer` (ID) <-- IDMSK is set to ~0
- `vec2` (ID,IDMSK)

#### Modifiers:
none
