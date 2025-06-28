# Welcome to the Caesar 3D renderer wiki!

Caesar 3D Renderer is a personal project dedicated to exploring the fascinating world of computer graphics and reinforcing C programming skills. This wiki serves as a central hub for documentation, project progress, and in-depth explanations of the concepts being implemented. The goal is to built a 3D render from the ground up.

## Project Overview
This project was born out of a passion for learning and a desire to delve deep into the mechanics of 3D rendering. The primary goals of the Caesar 3D Renderer are:

* **To serve as a learning platform**: A space to experiment with and understand fundamental computer graphics concepts.
* **To build a functional 3D renderer**: Implementing core features and functionalities in C with SDL3.
* **To document the development process**: Sharing knowledge and insights gained along the way.

## Current stage
* **Foundation Established**. the initial project structure is complete, includeing a Makefile, SDL3 integration for windowing and input, and a robust main loop - fundamental pixel-level rendering operations are implemented.

## Key Features
Below is a list of the currently implemented and planned features for the Caesar 3D Renderer.

### Implemented
* C/SDL3 Project Skeleton: A working Makefile and build process.
* Window and Renderer Initialization: Fullscreen window creation using SDL3.
* Color Buffer: A memory buffer to which we can write pixel data.
* Main Game Loop: A structured loop for input, updates, and rendering.
* Basic 2D Primitives: Functions to draw rectangles and grids directly to the color buffer.

Planned
* 3D Math Library: Vector and Matrix operations.
* Mesh Loading: Support for loading .obj files.
* Rasterization: Converting 3D triangles into 2D pixels.
* Shading & Texturing: Applying colors and textures to models.
* Lighting Models: Implementing basic lighting (e.g., Flat, Shading, Phong, etc.).
* Z-Buffering: Correct depth handling.

## Project Log & Tutorials
This section will be regularly updated with articles and tutorials explaining the concepts and techniques used in this project. It's a space for me to solidify my own understanding by teaching others.

## Known Issues
- [#1 Segfault when choosing the Display ID to be 0](https://github.com/expigo/Caesar/issues/1)
- [#2 Add boundary checks for draw_rect()](https://github.com/expigo/Caesar/issues/2)
- [#3 Inefficient Buffer Clearing](https://github.com/expigo/Caesar/issues/3)
- [#4 There are better (more efficient) implementations for draw_grid() available](https://github.com/expigo/Caesar/issues/4)