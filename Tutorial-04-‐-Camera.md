Depended libraries

* GLFW
* GLAD
* STB Image Loader
* GLM

In this tutorial, we render 1000 cubes in a 10x10x10 grid and add a camera to handle movement around. Besides, we have refactored the code into individual objects, which is detailed in article [Modularizing OpenGL Development with C++: Building Essential Classes](https://github.com/vquanghuy/learn-opengl/wiki/Modularizing-OpenGL-Development-with-C--:-Building-Essential-Classes).

<img width="400" alt="image" src="https://github.com/user-attachments/assets/9960ee66-64a8-4915-ac2c-249d1dbe202e" />
<img width="400" alt="image" src="https://github.com/user-attachments/assets/4bfade1a-1a4d-4cbf-93a3-48968f632030" />

# Keynotes

* **Shader Class**: Encapsulating shader loading, compilation, linking, and uniform setting.
* **GLWindow Class**: Managing GLFW window creation, OpenGL context, and basic window operations.
* **FPSLimiter Class**: Handling application timing and frame rate control.
* **Mesh Class**: Encapsulating vertex data (VAO, VBO, EBO) and drawing logic.
* **Camera Class**: Managing camera position, orientation, and view matrix calculation.
* **Cleaner** `main.cpp`: Shifting responsibility from main to dedicated classes.