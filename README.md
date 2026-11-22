# GlowSpace: A 3D Cozy Living Room ✨
### An interactive 3D living room in OpenGL — where light, motion and color come together

**GlowSpace** is an interactive 3D cozy living-room scene built with **C++, OpenGL 3.3, GLFW, GLAD and GLM**.
Walk around the room with the keyboard and mouse, switch the lights on and off, spin up the ceiling fan and slide the glass door open.


## Demo video

[![▶ Watch the full project demo](https://img.shields.io/badge/▶_Watch_Full_Project_Demo-Google_Drive-red?style=for-the-badge)](https://drive.google.com/file/d/1POXmOaYgrIuE5xzjqnd8zUHD06CzSbYH/view?usp=drive_link)

[![Click to watch the demo](Prototype/overview.png)](https://drive.google.com/file/d/1POXmOaYgrIuE5xzjqnd8zUHD06CzSbYH/view?usp=drive_link)

*Click the button or the picture above to watch the full walkthrough: walking through the room, the ceiling fan spinning up, the sliding door opening, and the lights switching on and off.*

## Screenshots

**Overview**
![Overview of the living room](Prototype/overview.png)

**Initial view**
![Initial view](Prototype/initial.png)

**Point light** — warm ceiling and lamp light
![Point light](Prototype/point-light.png)

**Spotlight** — floor lamp cone
![Spotlight](Prototype/spotlight.png)

**Sliding door**
![Sliding door](Prototype/sliding-door.png)



## Project requirements covered

| Requirement | How it is done in this project |
|---|---|
| **3D transformation** | Every object is built from cubes that are translated, scaled and rotated (`glm::translate`, `glm::scale`, `glm::rotate`) inside the `placeCube()` helper; grouped furniture shares a root transform. |
| **Viewing transformation** | A free-fly `Camera` class builds the view matrix (`glm::lookAt`) and a perspective projection (`glm::perspective`). Move with the keyboard, look with the mouse, zoom with the scroll wheel. |
| **Moving objects** | A **ceiling fan** that gradually speeds up and slows down, and a **sliding glass door** that glides open and closed. |
| **At least two kinds of light** | **Point lights** (with distance attenuation) and a **spotlight** (with inner/outer cone falloff), all computed with Phong lighting in the fragment shader. |
| **Different colors** | Sage accent wall, greige walls, navy sofa with mustard and rust cushions, terracotta rug, walnut wood, brass lamps, colorful books, white dining table and more. |

## Scene contents

L-shaped sectional sofa, glass coffee table, rug, wall-mounted TV with a premium cabinet, floor lamp (spotlight), side-table lamp,
floating bookshelf with books, dining table with chairs, potted plant, ceiling fan, sliding glass door with curtains, crown molding and baseboards.

## Controls

| Key / Input | Action |
|---|---|
| `W` `A` `S` `D` | Move forward / left / back / right |
| Mouse | Look around |
| Arrow keys | Look around (backup if mouse look misbehaves) |
| `Space` / `Left Ctrl` | Move up / down |
| Mouse wheel, or `Z` / `X` | Zoom in / out |
| `=` / `-` | Increase / decrease brightness of all lights |
| `1` | Toggle the point lights |
| `2` | Toggle the spotlight |
| `F` | Fan on / off (accelerates and decelerates smoothly) |
| `G` | Open / close the sliding door |
| `Tab` | Release / re-capture the mouse (needed to resize or move the window) |
| `M` | Maximize / restore the window |
| `Esc` | Quit |

## Tools & technologies

- C++ (Visual Studio 2022)
- OpenGL 3.3 core profile
- [GLFW 3](https://www.glfw.org/) — window, input
- [GLAD](https://glad.dav1d.de/) — OpenGL function loader
- [GLM](https://github.com/g-truc/glm) — vector/matrix math
- GLSL vertex and fragment shaders (Phong shading)

## Project structure

```
Prototype/                          screenshots used in this README
main.cpp                            scene, animation, render loop, input
camera.h                            free-fly camera
shader.h                            shader loading / uniform helpers
pointLight.h                        point light data + upload to shader
spotLight.h                         spotlight data + upload to shader
vertexShaderForPhongShading.vs      transforms vertices, passes position & normal
fragmentShaderForPhongShading.fs    Phong lighting (point lights + spotlight)
vertexShader.vs / fragmentShader.fs unlit shader used for the small light markers
Lighting.sln / Lighting.vcxproj     Visual Studio solution and project files
sphere.h, basic_camera.h,           left over from the course template (not used by the scene)
*Gouraud* shader files
```

## How to build and run

1. Install **Visual Studio 2022** with the *Desktop development with C++* workload.
2. Download **GLFW 3** (pre-compiled for Visual Studio), **GLAD** (OpenGL 3.3 core) and **GLM**.
3. In the project properties:
   - *C/C++ → General → Additional Include Directories*: add the GLFW, GLAD and GLM include folders.
   - *Linker → General → Additional Library Directories*: add the GLFW lib folder.
   - *Linker → Input → Additional Dependencies*: add `glfw3.lib` and `opengl32.lib`.
4. Add `glad.c` to the project.
5. Keep the `.vs` / `.fs` shader files in the same folder the program runs from (the project folder).
6. Build and run in **x64** mode.

## How the lighting works 

- The **vertex shader** places each vertex on screen and passes the world position and surface normal onward.
- The **fragment shader** runs once per pixel and adds up ambient, diffuse and specular light from every light source.
- Point and spot lights fade with distance (attenuation); the spotlight also fades toward the edge of its cone.

## Author

**Jeba Fariha** 
> Course: Computer Graphics & Animation Lab
