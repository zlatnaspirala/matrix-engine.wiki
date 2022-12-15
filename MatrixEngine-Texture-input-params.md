
<html>
<body>
<!--StartFragment-->

gl.TEXTURE_MAG_FILTER | Texture magnification filter | gl.LINEAR (default value), gl.NEAREST.
-- | -- | --
gl.TEXTURE_MIN_FILTER | Texture minification filter | gl.LINEAR, gl.NEAREST, gl.NEAREST_MIPMAP_NEAREST, gl.LINEAR_MIPMAP_NEAREST, gl.NEAREST_MIPMAP_LINEAR (default value), gl.LINEAR_MIPMAP_LINEAR.
gl.TEXTURE_WRAP_S | Wrapping function for texture coordinate s | gl.REPEAT (default value),gl.CLAMP_TO_EDGE, gl.MIRRORED_REPEAT.
gl.TEXTURE_WRAP_T | Wrapping function for texture coordinate t | gl.REPEAT (default value),gl.CLAMP_TO_EDGE, gl.MIRRORED_REPEAT.

<!--EndFragment-->
</body>
</html>

```
  var tex = {
    source: ["res/images/complex_texture_1/diffuse.png"],
    mix_operation: "multiply",
    params: {
      TEXTURE_MAG_FILTER: world.GL.gl.NEAREST, // NEAREST
      TEXTURE_MIN_FILTER: world.GL.gl.LINEAR // 
    }
  };
```