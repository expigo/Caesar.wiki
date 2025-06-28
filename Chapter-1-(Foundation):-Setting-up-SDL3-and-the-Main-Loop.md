# Project Log: Chapter 1 (Foundation) - Setting up SDL3 and Basic Rendering Pipeline
This initial implementation establishes the core foundation for the Caesar 3D renderer, focusing on setting up a robust SDL3-based graphic pipeline and implementing fundamental pixel-level operations.

[Browse the complete code for this chapter (tag: ch1-initial-setup)](https://github.com/expigo/Caesar/releases/tag/ch1-initial-setup)

## What the current code accomplishes
### Core Graphics Pipeline Setup
* Initializes SDL3 with video subsystem support and comprehensive error handling
* Creates a resizable window that adapts to display resolution, then switches to fullscreen borderless mode
* Establishes a software renderer with direct pixel buffer manipulation
* Implements a manual color buffer for pixel-perfect control over rendering

### Basic Rendering Operations:
* **Manual Pixel Buffer Management**: Allocates and manages a uint32_t color buffer representing each screen pixel
* **Grid Rendering**: Draws a debug grid with 10-pixel spacing to visualize coordinate systems
* **Rectangle Primitive**: Implements basic filled rectangle drawing with centered positioning support
* **Double Buffering**: Uses SDL textures to efficiently transfer the color buffer to the GPU

## Program Flow and Function Call Structure
The application follows a structured initialization → main loop → cleanup pattern with robust error handling:
1. **Initialization Phase**

```
main()
├── initialize_window()
│   ├── SDL_Init() - Initialize SDL video subsystem
│   ├── SDL_GetCurrentDisplayMode() - Query display resolution (with fallback)
│   ├── SDL_CreateWindow() - Create resizable window
│   ├── SDL_SetWindowFullscreen() - Switch to fullscreen borderless
│   └── SDL_CreateRenderer() - Create hardware-accelerated renderer
└── setup() [Only if initialization successful]
    ├── malloc() - Allocate color buffer memory (with error checking)
    └── SDL_CreateTexture() - Create streaming texture for pixel data
```

2. **Main Game Loop**
```
while (is_running) {
    process_input()
    ├── SDL_PollEvent() - Check for user input events
    ├── Handle SDL_EVENT_QUIT - Window close button
    └── Handle SDL_EVENT_KEY_DOWN - ESC key to exit
    
    update()
    └── [placeholder for 3D math magic - will come later]
    
    render()
    ├── clear_color_buffer() - Reset all pixels to background color
    ├── draw_grid() - Draw debug grid overlay
    ├── draw_rect() [Multiple calls]
    │   ├── Static positioned rectangle
    │   └── Dynamically centered rectangle
    ├── render_color_buffer()
    │   ├── SDL_UpdateTexture() - Copy pixel data to GPU texture
    │   └── SDL_RenderTexture() - Draw texture to backbuffer
    └── SDL_RenderPresent() - Swap buffers, display frame
}
```

3. **Cleanup Phase**
```
destroy_window()
├── free() - Deallocate color buffer memory
├── SDL_DestroyTexture() - Clean up texture resources
├── SDL_DestroyRenderer() - Clean up renderer resources
├── SDL_DestroyWindow() - Close window and free window resources
└── SDL_Quit() - Shutdown SDL subsystems
```

## Function Responsibilities
### Core System Functions
- `initialize_window()` - SDL Setup with error handling and fallback mechanisms
- `setup()` - allocate rendering resources
- `destroy_window()` - clean shutdown with complete resource deallocation (including texture cleanup)

### Input/Update Functions
- `process_input()` - event-driven input handling with immediate response
- `update()` - future home for 3D maths and scene updates

### Rendering Functions:
- `render()` - master rendering coordinator with proper render order
- `draw_grid()` - pixel-level grid rendering
- `draw_rect()` - pasic filled rectangle primitive
- `clear_color_buffer()` - full-screen color fill
- `render_color_buffer()` - bridge between CPU pixel buffer and GPU rendering

## Graphics Programming Terminology Dictionary
### Core Concepts
- **Color Buffer**: A block of memory representing each pixel's color value on screen, stored as a 1D array
- **Pixel Format (ARGB8888)**: 32-bit color representation with 8 bits each for Alpha, Red, Green, Blue channels
- **Double Buffering**: Technique using front and back buffers to prevent screen tearing during rendering
- **Rasterization**: Process of converting geometric shapes into individual pixels
- **Streaming Texture**: SDL texture optimized for frequent pixel data updates

### SDL3 Functions
- **SDL_Renderer**: Hardware-accelerated rendering context for drawing operations
- **SDL_Texture**: GPU-resident image data that can be efficiently drawn to screen
- **SDL_UpdateTexture()**: Function to upload pixel data from CPU memory to GPU texture
- **SDL_RenderPresent()**: Swaps front and back buffers to display the completed frame

### Memory and Performance
- **Row-Major Order**: 2D array stored in memory row by row, accessed as array[width * y + x]
- **Cache Locality**: Accessing memory in sequential order for better CPU performance
- **Pixel Addressing**: Mathematical conversion from 2D coordinates to 1D array index

### Rendering Pipeline Terms
- **Viewport**: The rectangular area of the screen where rendering occurs
- **Primitive**: Basic geometric shape (point, line, triangle, rectangle)
- **Frame**: Single complete image rendered to screen (typically 30 or 60 frames per second)
- **Backbuffer**: Hidden buffer where the next frame is drawn before being displayed


## Known Issues
- [#1 Segfault when choosing the Display ID to be 0](https://github.com/expigo/Caesar/issues/1)
- [#2 Add boundary checks for draw_rect()](https://github.com/expigo/Caesar/issues/2)
- [#3 Inefficient Buffer Clearing](https://github.com/expigo/Caesar/issues/3)
- [#4 There are better (more efficient) implementations for draw_grid() available](https://github.com/expigo/Caesar/issues/4)