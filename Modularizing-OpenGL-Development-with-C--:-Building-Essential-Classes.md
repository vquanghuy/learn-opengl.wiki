Developing applications with OpenGL in C++ can quickly lead to a monolithic `main` function as more features are added. To create a more organized, maintainable, and reusable codebase, it is beneficial to encapsulate different functionalities into dedicated classes. This article summarizes the process of modularizing a Learn OpenGL project by developing and integrating essential classes for managing shaders, windows, and timing.

## Developing a Shader Class

The first step in bringing structure to the project involved creating a `Shader` class. This C++ class was designed to encapsulate the complexities of loading shader source code from files, compiling the individual vertex and fragment shaders, and linking them into a single, usable OpenGL shader program.

A key design decision was to separate the object's construction from the resource-heavy loading process. The constructor was made lightweight, primarily responsible for storing the file paths of the shader sources. The actual OpenGL calls for compilation and linking were placed in a separate `load()` method. This approach allows the user of the class to control precisely when the loading occurs (ensuring an OpenGL context is available) and to explicitly check for errors during the loading process.

Proper resource management was addressed by adding a destructor (`~Shader()`) to the class. The destructor ensures that the OpenGL shader program is correctly deleted by calling `glDeleteProgram()` when the `Shader` object is no longer needed, preventing resource leaks.

To facilitate communication between the C++ application and the shader program, utility methods (`setBool`, `setInt`, `setFloat`, `setVec2`, `setVec3`, `setVec4`, `setMat2`, `setMat3`, `setMat4`) were implemented. These methods provide a convenient way to set the values of uniform variables within the active shader program.

Error checking during compilation and linking was refined by using an `enum class` to represent different shader types (Vertex, Fragment, Program), improving type safety and code clarity compared to using string literals. A standardized internal logging helper was also introduced to ensure consistent output format for compilation and linking errors, as well as warnings when attempting to use an invalid shader.

```cpp
class Shader
{
public:
    // Constructor stores the file paths but does NOT load or compile the shaders.
    Shader(const std::string& vertexPath, const std::string& fragmentPath);

    // Destructor to clean up the shader program
    ~Shader();

    // Prevent copying (shaders are not copyable)
    Shader(const Shader&) = delete;
    Shader& operator=(const Shader&) = delete;

    // Optional: Allow moving (transfer ownership)
    Shader(Shader&& other) noexcept;
    Shader& operator=(Shader&& other) noexcept;

    // Method to load, compile, and link the shader program.
    // This must be called AFTER creating the Shader object and
    // AFTER a valid OpenGL context has been made current.
    // Returns true on success, false on failure.
    bool load(); // Error logging is handled internally

    // Use/activate the shader
    // Only safe to call if isValid() is true
    void use() const;

    // Utility uniform functions
    // These methods allow setting uniform values from your C++ code
    // Only safe to call if isValid() is true
    void setBool(const std::string& name, bool value) const;
    void setInt(const std::string& name, int value) const;
    void setFloat(const std::string& name, float value) const;

    void setVec2(const std::string& name, const glm::vec2& value) const;
    void setVec2(const std::string& name, float x, float y) const;

    void setVec3(const std::string& name, const glm::vec3& value) const;
    void setVec3(const std::string& name, float x, float y, float z) const;

    void setVec4(const std::string& name, const glm::vec4& value) const;
    void setVec4(const std::string& name, float x, float y, float z, float w) const;

    void setMat2(const std::string& name, const glm::mat2& mat) const;
    void setMat3(const std::string& name, const glm::mat3& mat) const;
    void setMat4(const std::string& name, const glm::mat4& mat) const;

    // Get the program ID
    // Check this after calling load() to see if it was successful.
    GLuint getID() const { return ID; }

    // Helper to check if the shader program was loaded successfully
    bool isValid() const { return ID != 0; }


private:
    enum class ShaderType {
        VERTEX,
        FRAGMENT,
        PROGRAM
    };

    // The program ID
    GLuint ID = 0; // Initialize to 0 (invalid program ID)

    // Stored file paths
    std::string vertexFilePath;
    std::string fragmentFilePath;

    // Utility function for checking shader compilation/linking errors.
    // Reports errors using the internal logging function and returns true on success, false on failure.
    bool checkCompileErrors(GLuint shader, ShaderType type); // Updated signature

    // Helper function to read shader file source
    bool readShaderFile(const std::string& filePath, std::string& outCode);

    // Internal logging function for standardized error output
    void logError(const std::string& message) const;

    // Helper function to print a warning when attempting to set a uniform on an invalid shader.
    void warnInvalidUniformSet(const std::string& name) const;
};
```

## Developing a GLWindow Class

To manage the application's window and its associated OpenGL context, a `GLWindow` class was developed. This class takes responsibility for the platform-specific aspects of window creation and event handling using the GLFW library.

Similar to the `Shader` class, the initialization logic for GLFW, window creation, making the OpenGL context current, and loading GLAD was moved out of the constructor into a separate `create()` method. This allows the user to instantiate a `GLWindow` object and then explicitly call `create()` to perform the initialization, checking the boolean return value to handle potential failures gracefully.

The `GLWindow` class includes essential methods for managing the application's main loop and rendering process, such as `shouldClose()` (to check if the window is requested to close), `swapBuffers()` (to swap the front and back buffers), and `pollEvents()` (to process window events). A `clear()` method was also added to encapsulate the `glClearColor` and `glClear` calls.

A specific issue encountered during development related to the Xcode debugger on macOS, which could cause instability on immediate re-runs, was addressed by adding a static helper method `debuggerSleepWorkaround()` within the `GLWindow` class. This provides a convenient place to include the necessary delay as a workaround.

Resource cleanup for the window was handled in the `GLWindow`'s destructor, which calls `glfwDestroyWindow()`. For this single-window project setup, the `glfwTerminate()` call was also placed in the `GLWindow`'s destructor, ensuring GLFW is terminated when the window object is destroyed.

```cpp
class GLWindow
{
public:
    // Default Constructor: Initializes member variables but does NOT initialize GLFW, create the window, or load GLAD.
    GLWindow();

    // Destructor: Destroys the window and terminates GLFW (conditionally).
    ~GLWindow();

    // Prevent copying (windows are not copyable)
    GLWindow(const GLWindow&) = delete;
    GLWindow& operator=(const GLWindow&) = delete;

    // Optional: Allow moving (transfer ownership)
    GLWindow(GLWindow&& other) noexcept;
    GLWindow& operator=(GLWindow&& other) noexcept;

    // Method to initialize GLFW, create the window, make context current, and load GLAD.
    // This must be called AFTER creating the GLWindow object.
    // Returns true on success, false on failure.
    // Errors will be printed to cerr.
    bool create(int width, int height, const std::string& title, int glMajorVersion, int glMinorVersion);

    // Check if the window should close.
    bool shouldClose() const;

    // Swap the front and back buffers.
    void swapBuffers();

    // Poll for and process events.
    void pollEvents();

    // Check if the window was created successfully and GLAD loaded.
    bool isValid() const { return window != nullptr && gladLoaded; }

    // Get the underlying GLFWwindow pointer (use with caution).
    GLFWwindow* getGLFWwindow() const { return window; }

    // Get window dimensions
    int getWidth() const { return width; }
    int getHeight() const { return height; }
    float getAspectRatio() const { return static_cast<float>(width) / height; }

    // Set the framebuffer size callback
    void setFramebufferSizeCallback(GLFWframebuffersizefun callback);

    // Clear the color and/or depth buffers
    void clear(float r, float g, float b, float a, GLbitfield mask = GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);

    // --- Static helper for the debugger sleep workaround ---
    // Call this at the very beginning of your main function, before creating any GLWindow objects.
    static void debuggerSleepWorkaround(int seconds = 1);


private:
    GLFWwindow* window = nullptr; // The GLFW window pointer
    int width = 0;                // Initialize to 0
    int height = 0;               // Initialize to 0
    std::string title;
    bool gladLoaded = false;

    // Utility function for reporting errors
    void logError(const std::string& message) const;

    // Callback for framebuffer size changes (GLFW requires a static or global function)
    // We'll need to store a pointer to the GLWindow instance to handle this.
    // Alternatively, we can use GLFW's setUserPointer and a static callback.
    static void framebufferSizeCallback(GLFWwindow* window, int width, int height);
};
```

## Developing an FPSLimiter Class

To control the application's frame rate, a dedicated `FPSLimiter` class was created. This separates the concern of application timing from the window or rendering logic, making the components more focused and reusable. The `FPSLimiter` class uses C++ standard library components (`<chrono>`, `<thread>`) to calculate the time elapsed per frame and introduce delays to meet a target frames per second.

```cpp
class FPSLimiter {
public:
    // Constructor: Sets the target FPS.
    FPSLimiter(int targetFPS);
    
    // Method to call each frame to limit the frame rate.
    void limit();
    
    // Set a new target FPS.
    void setTargetFPS(int targetFPS);
    
    // Get the current target FPS.
    int getTargetFPS() const { return targetFPS; }
    
private:
    int targetFPS;
    double targetFrameTime;
    std::chrono::high_resolution_clock::time_point lastTime;
};
```

## Developing a Mesh Class

To manage the geometric data and its associated OpenGL buffer objects (VAO, VBO, EBO), a `Mesh` class was developed. This class encapsulates the raw vertex and index data that defines the shape of a 3D object.

The design of the `Mesh` class separates the storage of vertex and index data (handled in the constructor) from the OpenGL resource setup. A `setupMesh()` method is responsible for generating the VAO, VBO, and EBO, uploading the vertex and index data to the GPU, and configuring the vertex attribute pointers. This method must be called after a valid OpenGL context has been made current.

A `draw()` method was included to handle binding the VAO and issuing the `glDrawElements` call to render the mesh. Resource cleanup for the OpenGL buffer objects and the VAO is handled automatically in the `Mesh`'s destructor.

The `Mesh` class is designed to work with raw vertex and index data, typically provided by a separate model loading library when dealing with complex 3D model files.

```cpp
// Define a simple Vertex structure to hold common vertex attributes
// This makes it easier to pass vertex data around.
struct Vertex {
    glm::vec3 position;
    glm::vec3 normal;
    glm::vec2 texCoords;
    // Add other attributes like tangent, bitangent if needed
};

class Mesh
{
public:
    // Constructor: Stores the vertex and index data.
    // Does NOT generate OpenGL buffers or VAO here.
    Mesh(const std::vector<Vertex>& vertices, const std::vector<unsigned int>& indices);
    // Mesh(const std::vector<Vertex>& vertices, const std::vector<unsigned int>& indices, const std::vector<TextureInfo>& textures); // If handling textures

    // Destructor: Deletes the OpenGL buffers and VAO.
    ~Mesh();

    // Prevent copying (meshes are not copyable)
    Mesh(const Mesh&) = delete;
    Mesh& operator=(const Mesh&) = delete;

    // Optional: Allow moving (transfer ownership of OpenGL IDs)
    Mesh(Mesh&& other) noexcept;
    Mesh& operator=(Mesh&& other) noexcept;

    // Method to setup OpenGL buffers and VAO.
    // This must be called AFTER creating the Mesh object and
    // AFTER a valid OpenGL context has been made current.
    // Returns true on success, false on failure.
    // Errors will be printed to cerr.
    bool setupMesh();

    // Method to draw the mesh.
    // Requires the appropriate shader to be used beforehand.
    // Only safe to call if isValid() is true.
    void draw() const;

    // Check if the mesh was set up successfully (VAO is valid).
    bool isValid() const { return VAO != 0; }

    // Get the VAO ID (use with caution).
    GLuint getVAO() const { return VAO; }


private:
    // Mesh Data (stored in the object)
    std::vector<Vertex> vertices;
    std::vector<unsigned int> indices;
    // std::vector<TextureInfo> textures; // If handling textures

    // OpenGL Render Data (generated in setupMesh)
    GLuint VAO = 0; // Vertex Array Object
    GLuint VBO = 0; // Vertex Buffer Object
    GLuint EBO = 0; // Element Buffer Object (Index Buffer)

    // Utility function for reporting errors
    void logError(const std::string& message) const;

    // Helper function to setup the buffer objects and vertex attributes
    void setupBuffers();
};
```

## Developing a Camera Class

To manage the viewpoint and calculate the view transformation for the 3D scene, a `Camera` class was developed. This class encapsulates the camera's position, orientation (often represented by pitch and yaw angles), and utility vectors (Front, Up, Right, WorldUp).

The `Camera` class provides a method (`getViewMatrix()`) to calculate the view matrix using these attributes, typically employing `glm::lookAt`. It also includes methods (`processKeyboard`, `processMouseMovement`, `processMouseScroll`) to process user input from keyboard, mouse movement, and mouse scrolling to update the camera's position and orientation dynamically. An internal helper method is used to recalculate the camera's direction and orientation vectors whenever the pitch or yaw changes. This class centralizes the camera logic, making it easier to manage the viewpoint in the 3D scene.

```cpp
#ifndef CAMERA_H
#define CAMERA_H

#include <glad/gl.h> // Include glad
#include <glm/glm.hpp> // Core GLM
#include <glm/gtc/matrix_transform.hpp> // glm::lookAt, glm::perspective
#include <glm/gtc/constants.hpp> // For glm::pi

#include <vector>

// Defines several possible options for camera movement. Used as abstraction to stay away from window-system specific input methods
enum CameraMovement {
    FORWARD,
    BACKWARD,
    LEFT,
    RIGHT,
    UP,
    DOWN
};

// Default camera values
const float YAW         = -90.0f; // Yaw is initialized to -90.0 degrees since a yaw of 0.0 results in a direction vector pointing to the right so we initially rotate a bit to the left.
const float PITCH       =  0.0f;
const float SPEED       =  5.0f;
const float SENSITIVITY =  0.1f;
const float ZOOM        =  45.0f;

// An abstract camera class that processes input and calculates the corresponding Euler Angles, Vectors and Matrices for use in OpenGL
class Camera
{
public:
    // Camera Attributes (renamed to camel case)
    glm::vec3 position;
    glm::vec3 front;
    glm::vec3 up;
    glm::vec3 right;
    glm::vec3 worldUp;

    // Euler Angles
    float yaw;
    float pitch;

    // Camera options
    float movementSpeed;
    float mouseSensitivity;
    float zoom;

    // Constructor with vectors
    Camera(glm::vec3 position = glm::vec3(0.0f, 0.0f, 0.0f), glm::vec3 up = glm::vec3(0.0f, 1.0f, 0.0f), float yaw = YAW, float pitch = PITCH);

    // Constructor with scalar values
    Camera(float posX, float posY, float posZ, float upX, float upY, float upZ, float yaw = YAW, float pitch = PITCH);

    // Returns the view matrix calculated using Euler Angles and the LookAt Matrix
    glm::mat4 getViewMatrix() const;

    // Processes input received from any keyboard-like input system. Accepts input parameter in the form of camera defined ENUM (to abstract it from windowing systems)
    void processKeyboard(CameraMovement direction, float deltaTime);

    // Processes input received from a mouse input system. Expects the offset value in both the x and y direction.
    void processMouseMovement(float xoffset, float yoffset, bool constrainPitch = true);

    // Processes input received from a mouse scroll-wheel event. Only requires input on the vertical wheel-axis
    void processMouseScroll(float yoffset);

private:
    // Calculates the front vector from the Camera's (updated) Euler Angles
    void updateCameraVectors();
};
#endif
```

## Developing an AssetManager Class

To centralize and simplify the management of asset file paths within the application, an `AssetManager` class was developed. This class functions as a static utility, eliminating the need to hardcode directory paths repeatedly when loading resources.

The `AssetManager` allows a single global base directory for all assets to be set using a static method (`setBaseDirectory`). It then provides static getter methods (`getShaderDirectory`, `getTextureDirectory`) to retrieve specific subdirectory paths for different asset types, derived from the base directory. Furthermore, it includes static methods (`getShaderPath`, `getTexturePath`) that automatically construct the complete file path for a given filename by combining the base directory, the type-specific directory, and the provided filename.

This centralized approach improves code organization, reduces redundancy, and enhances maintainability. The `AssetManager` also provides preprocessor macros (`SHADER_PATH`, `TEXTURE_PATH`) as a convenient shorthand for calling its path-getting methods, further simplifying resource loading calls.

```cpp
#ifndef ASSETMANAGER_H
#define ASSETMANAGER_H

#include <string>
#include <iostream> // For potential logging

class AssetManager
{
public:
    // Set the global base directory for all assets.
    // This should typically be called once at the beginning of the application.
    static void setBaseDirectory(const std::string& dir);
    
    // Get the global base directory.
    static const std::string& getBaseDirectory();
    
    // Get the directory for shaders (derived from base directory).
    static std::string getShaderDirectory();
    
    // Get the directory for textures (derived from base directory).
    static std::string getTextureDirectory();
    
    // Get the full path for a shader file.
    // Combines base directory, shader directory, and filename.
    static std::string getShaderPath(const std::string& filename);
    
    // Get the full path for a texture file.
    // Combines base directory, texture directory, and filename.
    static std::string getTexturePath(const std::string& filename);
    
private:
    // Static member to store the global base directory.
    static std::string baseDirectory;
    
    // Private constructor to prevent instantiation (it's a static utility class)
    AssetManager() = delete;
};

// Define macros to get the full paths for assets
#define SHADER_PATH(filename) AssetManager::getShaderPath(filename)
#define TEXTURE_PATH(filename) AssetManager::getTexturePath(filename)

#endif // ASSETMANAGER_H
```

## Developing a CubeTexture Class

To handle the loading and management of OpenGL cube map textures specifically for elements like skyboxes, a `CubeTexture` class was created. This class is designed to be consistent with the structure of the general `Texture` class, separating the object's creation from the OpenGL resource loading.

The `CubeTexture` class stores the file paths for the six faces of the cubemap during construction but defers the actual loading process to its `load()` method. The `load()` method is responsible for loading the image data (typically with a library like `stb_image.h`), creating the OpenGL `GL_TEXTURE_CUBE_MAP` object, and configuring its parameters.

The class provides methods (`bind`, `unbind`) for activating texture units and binding or unbinding the cubemap texture. It also includes methods (`isValid`, `getID`) to check if the texture was loaded successfully and retrieve its OpenGL identifier. Move constructors and assignment operators are implemented to ensure correct resource ownership transfer, and the destructor handles the cleanup of the OpenGL texture resource. The `CubeTexture` class acts as a dedicated container for the cubemap texture resource, intended to be used by other scene elements like the `Skybox`.

```cpp
#ifndef CUBETEXTURE_H
#define CUBETEXTURE_H

#include <vector>
#include <string>
#include <glad/gl.h>

#include <iostream>

class CubeTexture
{
public:
    // Constructor: Stores the file paths but does NOT load the images or create the OpenGL texture.
    CubeTexture(const std::vector<std::string>& faces);

    // Destructor: Deletes the OpenGL texture object.
    ~CubeTexture();

    // Prevent copying (textures are not copyable)
    CubeTexture(const CubeTexture&) = delete;
    CubeTexture& operator=(const CubeTexture&) = delete;

    // Allow moving (transfer ownership)
    CubeTexture(CubeTexture&& other) noexcept;
    CubeTexture& operator=(CubeTexture&& other) noexcept;

    // Method to load the images, create the OpenGL cubemap texture, and configure it.
    // This must be called AFTER creating the CubeTexture object and
    // AFTER a valid OpenGL context has been made current.
    // Returns true on success, false on failure.
    // Errors will be printed to cerr.
    bool load();

    // Bind the cubemap texture to a specific texture unit.
    // Only safe to call if isValid() is true.
    void bind(GLuint textureUnit = 0) const; // Default to texture unit 0

    // Unbinds the cubemap texture from a specific texture unit
    void unbind(unsigned int textureUnit = 0) const; // Unbind from GL_TEXTURE_CUBE_MAP target

    // Check if the texture was loaded and created successfully.
    bool isValid() const { return ID != 0; }

    // Get the OpenGL texture ID.
    GLuint getID() const { return ID; }

private:
    GLuint ID = 0; // The OpenGL texture ID (0 indicates invalid/not loaded)
    std::vector<std::string> faces; // Stored file paths to the cubemap faces

    // Utility function for reporting errors
    void logError(const std::string& message) const;
};

#endif // CUBETEXTURE_H
```