# Game Engine

A 3D software renderer in C++. SFML only opens the window and fills 2D triangles: the matrices, the camera, the projection and the lighting are computed on the CPU, to learn how the graphics pipeline works before using the GPU.

![Renderer demo](docs/demo.gif)

Full quality video: [docs/demo.mp4](docs/demo.mp4)

## Branches

| Branch | Platform | Content |
|---|---|---|
| `master` | Linux, makefile | First version, everything in `main.cpp`, with a rotating plane |
| `Windows` | Windows, CMake | Latest version, split into files, with a camera class and lighting |

This page describes the `Windows` branch.

## How it works

For every triangle in the mesh:

1. The world matrix places it in the scene.
2. Its normal is computed, and it is skipped if it faces away from the camera.
3. If lighting is on, its color is scaled by the angle between the normal and the light.
4. The view and projection matrices take it to screen coordinates.
5. The triangles are sorted by depth and drawn from back to front (painter's algorithm).

The matrix and projection code follows the approach of the 3D engine series by [javidx9](https://github.com/OneLoneCoder/Javidx9).

## Controls

- Left mouse drag: move the camera
- `Debug Console` panel: lighting, wireframe, axes and mouse sensitivity

## Structure

| Path | Content |
|---|---|
| `src/main.cpp` | Window, input and render loop |
| `src/math` | Vectors and 4x4 matrices |
| `src/geometry` | Triangles, meshes and a loader for `.obj` files |
| `src/scene` | Camera; object and scene are still empty shells |
| `src/core`, `src/render` | Engine and renderer classes, not used yet |

## Build

It needs Visual Studio 2022 and CMake 3.16 or later. The `lib/` folder is not in the repository, so create it first:

- `lib/SFML-3.0.2`: [SFML 3.0.2](https://www.sfml-dev.org/download/sfml/3.0.2/) for Visual C++, 64-bit
- `lib/imgui`: the sources of [Dear ImGui](https://github.com/ocornut/imgui) 1.91.9b and [ImGui-SFML](https://github.com/SFML/imgui-sfml) together in one folder

```
cmake -S . -B build -A x64
cmake --build build --config Release
```

Copy the files in `lib/SFML-3.0.2/bin` next to the executable before running it.

## Known issues

- Without a depth buffer, triangles that cross each other are drawn incorrectly.
- Triangles are not clipped, so geometry behind the camera or at the edges can look wrong.
- The `Resolution` slider has no effect after the program starts, because the plane is generated only once.
- The options in the `Graph` and `View` menus do nothing yet.
- Compiled files (`main.o`, `sfml-app-test`) were committed by mistake.

## Pending

- [ ] Finish the refactoring: move the render loop to the engine and renderer classes
- [ ] Rotate the camera and move it with the keyboard
- [ ] Load `VideoShip.obj` with the existing `.obj` loader
- [ ] Clip triangles and add a depth buffer
- [ ] Draw with the GPU using shaders
- [ ] Remove the compiled files and unify both branches
