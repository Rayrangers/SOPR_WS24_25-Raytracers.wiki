# Project Architecture

## Packages

### ***`rayrangers.raytracer.algorithm`***

![package_algorithm.svg](images/package_algorithm.svg)

This package contains classes and interfaces related to the raytracing algorithm, including the core rendering logic, ray representation, and hit record management. Included classes are:

- `Renderer`: Handles the rendering process using raytracing.
- `Ray`: Represents a ray with an origin and direction.
- `HitRecord`: Stores information about the intersection of a ray with a hittable object.
- `Shader`: Calculates the surface color of an object based on lighting, material properties, angles, normal vectors and other factors.

### ***`rayrangers.raytracer.math`***

![package_math.svg](images/package_math.svg)

This package includes mathematical classes and utilities used in the ray tracing process. Included classes are:

- `Vector3D`: Represents a vector in 3D space.
- `Vertex3D`: Represents a point in 3D space.
- `TrafoMatrix`: Represents a transformation matrix for three kinds of transformations: translation, scaling and rotation.

### ***`rayrangers.raytracer.parser`***

![package_parser.svg](images/package_parser.svg)

This package contains parsers for the file formats that are frequently used in the raytracing process, namely OBJ and MTL files. Included classes are:

- `ObjParser`: Parses Wavefront OBJ files.
- `MtlParser`: Parses Wavefront MTL files.
- `SceneParser`: Parses scene descriptions from JSON files.

### ***`rayrangers.raytracer.view`***

![package_view.svg](images/package_view.svg)

This package includes classes related to the graphical representation of the raytracing process. Included classes are:

- `ViewPane`: Represents the viewpane where the rendered image is displayed.
- `Pixel`: Represents a single pixel in the viewpane.

### ***`rayrangers.raytracer.world`***

![package_world.svg](images/package_world.svg)

This package contains classes representing the elements of the 3D world being rendered. Included classes are:

`Camera`: Represents the camera in the 3D world.
`Entity`: Represents an entity in the 3D world.
`Material`: Represents the material of an entity described by a Wavefront MTL file.
`Scene`: Represents the scene to be rendered.

## Interfaces

### ***`Hittable`***

The interface `Hittable` represents all objects that can be hit by a ray, including the classes `Scene`, `Entity`, `Face` and `Triangle` from the world package, as well as the classes `BoundingVolumeHierarchy`, `BoundingVolume` and `BoundingBox` from the algorithm package that relate to the BVH tree. The UML class diagram below omits the specifics of the BVH tree as they are explained in the [Performance Optimization](#performance-optimization---bounding-volume-hierarchy) section in more detail.

![interface_hittable.svg](images/interface_hittable.svg)

### ***`Transformable`***

The interface `Transformable` represents all objects that are transformable in 3D space, including `Entity`, `Vector3D` and `Vertex3D`. Being transformable embraces being

- translatable in x1/x2/x3-direction
- scalable in x1/x2/x3-direction
- rotatable around the x1/x2/x3-axis

The advantage of this interface is that it reduces the number of operations needed to apply transformations. Instead of performing each transformation step on every vertex individually, a cumulative transformation matrix is computed once and then applied to each vertex using the `transform` method.

However, the case of `Camera` is treated differently. Since a camera is not scalable, this class does not implement the `Transformable` interface. Instead, the scaling or rotation operations are executed on the position vertex and the three base vectors of the camera individually.

![interface_transformable.svg](images/interface_transformable.svg)

## Performance Optimization - Bounding Volume Hierarchy

![bvh_uml.svg](images/bvh_uml.svg)

A Bounding Volume Hierarchy (BVH) is is used to improve runtime of the raytracer during the rendering process. It achieves this by organizing the triangles of an entity into a tree-like structure of bounding volumes. With this data structure, a large portion of triangles making up an object can be ruled out. This significantly reduces the number of mathematically expensive intersection tests, leading to an improvement of speed during the rendering process.

### GoF Pattern - Composite

The BVH tree data structure makes use of the structural **Composite** pattern. A simplified UML class diagram showcasing how it is applied in this project is provided below.

![Composite_pattern.svg](images/Composite_pattern.svg)

The `Hittable` interface takes the role of the **Component** in the **Composite** pattern. It defines the common interface for nodes in the tree and thus allows for either `BoundingVolume` objects representing an inner node (i.e. the **Composite** role) or a single `Face` object taking the place of a leaf node (i.e. the **Leaf** role). The tree can then simply be traversed by calling the `hit`method, which will recursively call the `hit`methods of child nodes until a single leaf node is reached.

A specific BVH tree produced by this pattern is illustrated in the following UML object diagram.

![objectdia_bvh.svg](images/objectdia_bvh.svg)

## Extensibility

The architecture can be extended in a number of respects:

- The abstract class `Face` represents any kind of surface an entity is composed of. Beside the class `Triangle`, more classes can be added that extend this abstract class, including polygons such as `Rectangle` and `Square` or 3D shapes such as `Sphere`. In the case of an `Entity` representing a sphere, its list of faces would contain one single face of type `Sphere`.
- The classes `Entity` and `Face` could be made `Clonable` to allow parsing the same kind of template entity only once from an OBJ file and creating new instances by copying its faces and other attributes. In this way, performance can be enhanced by reducing parsing overhead when several instances of the same template entity are placed in the scene.
- The class `Scene` contains a map of cameras. This allows to extend the graphical user interface such that several cameras can be added to the scene. To render the scene, a single camera can then be selected with the help of its UUID.
- The class `Shader` is designed to calculate the color of pixels using the Blinn-Phong shading model. This class can be extended to implement other features such as different shading models, ambient occlusion or reflections to achieve different visual effects.
