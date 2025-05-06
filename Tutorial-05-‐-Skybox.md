Depended libraries

* GLFW
* GLAD
* STB Image Loader
* GLM

In this tutorial, we rendered the skybox using the newly added `Skybox` and `CubeTexture` classes. Additionally, we refactored the `draw` method of the `Mesh` class to accept the view and projection matrices as parameters, and we introduced the `AssetManager` to simplify base directory paths.

<img width="400" alt="tut-05-skybox" src="https://github.com/user-attachments/assets/6ac7f9fd-7402-4e8a-b36d-ba6645aaec67" />

# Keynotes

- **CubeTexture Class**: Developed to manage OpenGL cube map textures, separating creation from loading and integrating with the AssetManager.
- **AssetManager Class**: Created as a static utility to centralize asset path management and provide simplified path retrieval via methods and macros.
- **Skybox Class**: Introduced to encapsulate the geometry and rendering logic specifically for drawing the scene's background using a CubeTexture and Shader.
- **Refactored Draw Method**: The Mesh class's draw method was updated to accept view, projection, and model matrices, centralizing transformation uniform setting.
- **Xcode Resource Setup**: Discussed the need to configure Xcode to copy asset resources and maintain the directory structure for the AssetManager to function correctly.