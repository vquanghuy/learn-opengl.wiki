# Issue 1

An OpenGL rendering problem occurred where textures were not mapping correctly onto 3D geometry, resulting in visual artifacts like those shown in the provided image.

![image](https://github.com/user-attachments/assets/8dc6c48d-a1fb-4b69-8978-b23159520d11)

## Solution

The core problem was an attribute mismatch: vertex data was being sent with three attributes (position, normal, texture coordinates), but the vertex shader was only configured to receive two (position, texture coordinates). This led to the texture coordinates being misinterpreted. The solution was to modify the vertex shader to include the missing normal attribute declaration.

```glsl
layout (location = 0) in vec3 aPos;
layout (location = 1) in vec2 aTexCoord; // Only 2 attributes declared
```