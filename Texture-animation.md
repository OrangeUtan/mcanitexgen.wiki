A texture animation describes how a texture is animated.<br>

## Structure
```yaml
<name>:
  texture: <string>
  interpolate: <boolean>
  states: [...]
  sequences:
    <sequence_name>:
      - {...}
      ...
  animation:
    - {...}
    ...
```

### Name
The name of the texture animation. Has no influence on the output file, only used when referencing aniamtions.

### Texture (string)
Relative path to the texture file. Generates the resulting '.mcmeta' file in the same directory.<br>
E.g. `texture: "textures/item/stick.png"` will create the animation file 'textures/item/stick/stick.png.mcmeta'

### Interpolate (boolean)
Wether to interpolate between frames

### States (list)
A list of animation states

### Sequences (object)
A collection of named sequences

### Animation (list)
The animation
