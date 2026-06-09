# Procedural Terrain Generator

![Showcase](-s128-r30.png)

A procedural terrain generation tool written in C# using OpenGL and Silk.NET.

The project generates terrain meshes from scratch using the Diamond-Square algorithm and renders them with dynamic lighting, vertex normals, and texture support.

---

## Features

### Terrain Generation

* Diamond-Square terrain generation algorithm
* Configurable terrain size (2ⁿ + 1)
* Adjustable roughness parameter
* Randomized terrain generation

### Mesh Generation

* Procedural vertex generation
* Automatic triangle mesh creation
* UV coordinate generation
* Heightmap-based terrain construction

### Rendering

* OpenGL rendering pipeline
* Phong shading
* Vertex normal calculation
* Texture mapping support
* Perspective and orthographic cameras

### Terrain Visualization

* Height-based color assignment
* Water regions
* Ground regions
* Mountain regions

### Runtime Interaction

* Camera controls
* Wireframe-ready mesh structure
* Dynamic subdivision
* Dynamic simplification (LOD-style demonstration)

---

## Technical Highlights

### Implemented From Scratch

* Diamond-Square terrain generation
* Heightmap generation
* Terrain triangulation
* Vertex normal computation
* UV generation
* Terrain color classification
* Mesh subdivision
* Mesh simplification

---

## Generation Pipeline

1. Generate a heightmap using the Diamond-Square algorithm.
2. Convert heightmap values into terrain vertices.
3. Generate triangle indices for the terrain mesh.
4. Calculate face normals.
5. Accumulate and normalize vertex normals.
6. Generate UV coordinates.
7. Assign terrain colors based on elevation.
8. Render the final mesh using OpenGL.

---

## Controls

| Key         | Action                  |
| ----------- | ----------------------- |
| T           | Toggle texture          |
| I           | Toggle Phong shading    |
| P           | Toggle perspective mode |
| C           | Reset camera            |
| S           | Subdivide terrain       |
| U           | Simplify terrain        |
| Mouse Wheel | Zoom                    |
| Left Mouse  | Rotate camera           |

---

## Technologies

* C#
* .NET
* OpenGL
* Silk.NET

---

## Example Results

### Generated Terrain with one subdivision level

![Terrain](-s512-r50OneSubdiv.png)


## Author

**Anastasia Grigoryan**

Technical Artist | Unreal Engine | Procedural Generation | Computer Graphics
