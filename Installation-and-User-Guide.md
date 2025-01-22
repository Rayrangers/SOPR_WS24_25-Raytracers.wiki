# Installation

# User Guide

## Main Window
(main window image here)

### Objects
* The **"+" button** allows adding a new object. After selecting a `.obj` file in the file dialog, the configuration window for the object opens automatically. (see [Object configuration window](#object-configuration-window))
* Added objects are displayed in a list, where they can be selected, deleted, or reconfigured. _(not yet implemented)_

### Light Sources 
* The **"+" button** opens the configuration window for light sources to add and set a light source (see [Light source configuration](#light-sources-configuration-window)).

### Camera
Here you can configure the settings of the camera.
* **Position** sets the exact x-, y-, and z-coordinates of the camera in the 3D space.
* **Angle** adjusts the orientation of the camera:
  - **Roll**: Rotation along the visual axis.
  - **Pitch**: Tilt up or down.
  - **Yaw**: Rotation to the left or right. 
* **Distance** defines the distance between the camera and the selected object.
* **Field of view** specifies the angular range visible to the camera. A higher value increases the visible area, while a lower value narrows the focus.

### Rendering
Here you can configure the settings of the rendering.
* **Resolution** configures the width and height of the output image. Higher values provide greater detail but increase computation time. _(not yet implemented)_
* **Pane Width** sets the width of the camera section in the scene.  _(not yet implemented)_
* **Anti-aliasing** is the process for smoothing edges in order to reduce “staircase effects”. This is enabled by default.
* **Shading** controls the lighting and shading effects in the scene. This is enabled by default.

### Other Buttons
* **Start**: Initiates the ray tracing process to compute the image.
* **Result**: Switches to the results window to display the rendered scene.
* **Import**: Loads a previously saved rendering.
* **Export**: Saves the current rendering as a file.
* **Progress bar**: Displays the current progress of the rendering as a percentage.

## Object Configuration Window
(obj config image here)

This section allows configuring the properties of the object being added:
* **Position** defines the x-, y-, and z-coordinates of the object in 3D space, determining its exact location. _(not yet implemented)_
* **Scaling** adjusts the size of the object along the x-, y-, and z-axes. Larger values increase the dimensions, while smaller values shrink the object. _(not yet implemented)_
* **Rotation** specifies the orientation of the object using x-, y-, and z-axes. _(not yet implemented)_
  - Rotating along the **x-axis** tilts the object forward or backward.
  - Rotating along the **y-axis** turns the object left or right.
  - Rotating along the **z-axis** spins the object clockwise or counterclockwise.

## Light Sources Configuration Window
(light sources config image here)

This section allows configuring the properties of the light sources in the scene:
* **Position** defines the x-, y-, and z-coordinates of the light source, determining its exact location in 3D space. _(not yet implemented)_
* **Light Intensity** controls the brightness of the light source. Higher values produce stronger lighting, while lower values create softer illumination. _(not yet implemented)_
* **Color** sets the color of the light source, which influences the overall tone and mood of the scene. _(not yet implemented)_
