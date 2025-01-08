
## Opengles3.0 


Source: https://developer.mozilla.org/en-US/docs/Web/API/WebGLRenderingContext/texImage2D

```js						
// WebGL1

// texSubImage2D(target, level, xoffset, yoffset, width, height, format, type, pixels) // pixels is a TypedArray or a DataView

// texSubImage2D(target, level, xoffset, yoffset, format, type, pixels)

// WebGL2

// texSubImage2D(target, level, xoffset, yoffset, width, height, format, type, offset)

// texSubImage2D(target, level, xoffset, yoffset, width, height, format, type, source)

// texSubImage2D(target, level, xoffset, yoffset, width, height, format, type, pixels, srcOffset)
```


```js
world.GL.gl.texImage2D(world.GL.gl.TEXTURE_2D,
  0, 
  world.GL.gl.RGBA, 
  object.textures[t].image.width/object.texParams.spriteAnimation.shema[0],
  object.textures[t].image.height/object.texParams.spriteAnimation.shema[1],
  0,
  world.GL.gl.RGBA,
  world.GL.gl.UNSIGNED_BYTE,
  object.textures[t].image);
```