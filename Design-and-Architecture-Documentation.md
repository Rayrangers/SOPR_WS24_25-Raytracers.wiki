# Project Architecture

## Packages

### ***`rayrangers.raytracer.algorithm`***

### ***`rayrangers.raytracer.math`***

### ***`rayrangers.raytracer.parser`***

### ***`rayrangers.raytracer.view`***

### ***`rayrangers.raytracer.world`***

## Interfaces

### ***`Hittable`***

![interface_hittable.svg](images/interface_hittable.svg)

### ***`Transformable`***

![interface_transformable.svg](images/interface_transformable.svg)

## Performance Optimization - Bounding Volume Hierarchy

A Bounding Volume Hierarchy is used to enhance runtime performance of the raytracer.

### GoF Pattern - Composite

The BVH tree data structure makes use of the structural Composite pattern. A simplified UML class diagram showcasing how it is applied in this project is provided below.

![Composite_pattern.svg](images/Composite_pattern.svg)

The `Hittable` interface takes the place of the component role in the Composite pattern. It defines the common interface for nodes in the tree and thus allows for either `BoundingVolume` objects representing an inner node (i.e. the Composite role) or a single `Face` object taking the place of a leaf node. The tree can then simply be traversed by calling the `hit`-method, which will recursively call the `hit`-methods of child nodes until a single leaf node is reached.

A specific BVH tree produced by this pattern is illustrated in the following UML object diagram.

![objectdia_bvh.svg](images/objectdia_bvh.svg)

## Extensibility

The architecture can be extended in a number of respects:

- The abstract class `Face` represents any kind of surface an entity is composed of. Beside the class `Triangle`, more classes can be added that inherit from this abstract class, including polygons such as `Rectangle` and `Square` or 3D shapes such as`Sphere`. In the case of an `Entity` representing a sphere, its list of faces would contain one single face of type `Sphere`.
- The classes `Entity` and `Face` could be made `Clonable` to allow parsing the same kind of template entity only once from an OBJ file and creating new instances by copying its faces and other attributes. In this way, performance can be enhanced by reducing parsing overhead when several instances of the same template entity want to be placed in the scene.
- The class `Scene` contains a map of cameras. This allows to extend the graphical user interface such that several cameras can be added to the scene. To render the scene, a single camera can then be selected with the help of its UUID.
- The class `Shader` is designed to calculate the color of pixels using the Blinn-Phong shading model. This class can be extended to implement other features such as different shading models, ambient occlusion or reflections to achieve different visual effects.
