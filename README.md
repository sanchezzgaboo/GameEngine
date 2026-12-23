# Game Engine

A 3D software renderer in C++. SFML only opens the window and fills 2D triangles: the matrices, the camera, the projection and the lighting are computed on the CPU, to learn how the graphics pipeline works before using the GPU.

![Renderer demo](docs/demo.gif)

The video shows the `Windows` branch. Full quality: [docs/demo.mp4](docs/demo.mp4)

## Branches

| Branch | Platform | Content |
|---|---|---|
| `master` | Linux, makefile | First version, everything in `main.cpp`, with a rotating plane |
| `Windows` | Windows, CMake | Latest version, split into files, with a camera class and lighting |

This page describes both. The build steps below are for `master`; the `Windows` branch has its own README.

## How it works

For every triangle in the mesh:

1. The world matrix places it in the scene.
2. Its normal is computed, and it is skipped if it faces away from the camera.
3. If lighting is on, its color is scaled by the angle between the normal and the light.
4. The view and projection matrices take it to screen coordinates.
5. The triangles are sorted by depth and drawn from back to front (painter's algorithm).

After this project I moved to drawing with the GPU, in [OpenGLProject](https://github.com/sanchezzgaboo/OpenGLProject).

## Controls

- Left mouse drag: move the camera
- `Debug Console` panel: wireframe, axes and mouse sensitivity

## Build

It needs `g++`, OpenGL and SFML 3.0.2 at `~/SFML-3.0.2`. Dear ImGui and ImGui-SFML are included.

```
make
./sfml-app-test
```

## Credits

The theory and much of the code come from the series "Code-It-Yourself! 3D Graphics Engine" by [javidx9 (OneLoneCoder)](https://github.com/OneLoneCoder/Javidx9), which taught me how 3D graphics work on the CPU:

1. [Triangles and projection](https://youtu.be/ih20l3pJoeU)
2. [Normals, culling, lighting and object files](https://youtu.be/XgMWc6LumG4)
3. [Cameras and clipping](https://youtu.be/HXSuNxpCzdM)

The matrix functions, the `.obj` loader and the rendering steps are his, with small changes to use SFML types. `VideoShip.obj` is also from his repository. My work is the port to SFML, the interface, the plane generator and the camera movement with the mouse.

His code is licensed under the GNU GPLv3, so this repository uses the same license. See [LICENSE](LICENSE).

## Known issues

- Without a depth buffer, triangles that cross each other are drawn incorrectly.
- Triangles are not clipped, so geometry behind the camera or at the edges can look wrong.
- The options in the `Graph` and `View` menus do nothing yet.
- Compiled files (`main.o`, `sfml-app-test`) were committed by mistake.

## Pending

- [ ] Rotate the camera and move it with the keyboard
- [ ] Load `VideoShip.obj` with the existing `.obj` loader
- [ ] Clip triangles and add a depth buffer
- [ ] Draw with the GPU using shaders
- [ ] Remove the compiled files and unify both branches
