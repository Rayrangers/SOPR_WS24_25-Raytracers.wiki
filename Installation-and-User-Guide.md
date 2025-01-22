# Installation

## Requirements
* **Java Runtime Environment (JRE)**: Version 8 or higher.

## Steps to Run
1. Download the `.jar` file. It can be found [here](https://github.com/Rayrangers/SOPR_WS24_25-Raytracers/releases/tag/v1.0).
2. Run the application using the following command in your terminal: `java -jar SOPR_WS24_25-Raytracers.jar -path artifacts/scene.json -output artifacts/test.png`


# User Guide

## Main Window
![MainWindow](https://github.com/user-attachments/assets/e789e97a-cded-4e46-ac14-fb6fec37413f)

### Menu Bar
see [here](#menu-bar-1).

### Objects
* The **"+" button** allows adding a new object. After selecting a `.obj` file in the file dialog, the configuration window for the object opens automatically. (see [Object configuration window](#object-configuration-window))
* Added objects are displayed in a list, where they can be selected, deleted, or reconfigured. _(not yet implemented)_

### Light Sources 
* The **"+" button** opens the configuration window for light sources to add and set a light source (see [Light source configuration](#light-sources-configuration-window)).

### Camera
This section allows configuring the settings of the camera:
* **Position** sets the exact **x-**, **y-**, and **z-coordinates** of the camera in the 3D space.
* **Angle** adjusts the orientation of the camera:
  - **Roll**: Rotation along the visual axis.
  - **Pitch**: Tilt up or down.
  - **Yaw**: Rotation to the left or right. 
* **Distance** defines the distance between the camera and the selected object.
* **Field of view** specifies the angular range visible to the camera. A higher value increases the visible area, while a lower value narrows the focus.

### Rendering
This section allows configuring the settings of the rendering:
* **Resolution** configures the **width** and **height** of the output image. Higher values provide greater detail but increase computation time. _(not yet implemented)_
* **Pane Width** sets the width of the camera section in the scene.  _(not yet implemented)_
* **Anti-Aliasing** is the process for smoothing edges in order to reduce “staircase effects”. This is enabled by default.
* **Shading** controls the lighting and shading effects in the scene. This is enabled by default.

### Other Buttons
* **Start** initiates the ray tracing process to compute the image.
* **Result** switches to the [results window](#result-window) to display the rendered image.
* **Import** loads a previously saved rendering.
* **Export** saves the current rendering as a file.
* **Progress Bar** displays the current progress of the rendering as a percentage.

## Object Configuration Window
![ObjectConfiguration](https://github.com/user-attachments/assets/85bec77a-d037-4802-9725-5656c8d9929d)

This section allows configuring the properties of the object being added:
* **Position** defines the **x-**, **y-**, and **z-coordinates** of the object in 3D space, determining its exact location. _(not yet implemented)_
* **Scaling** adjusts the size of the object along the **x-**, **y-**, and **z-axes**. Larger values increase the dimensions, while smaller values shrink the object. _(not yet implemented)_
* **Rotation** specifies the orientation of the object using x-, y-, and z-axes. _(not yet implemented)_
  - Rotating along the **x-axis** tilts the object forward or backward.
  - Rotating along the **y-axis** turns the object left or right.
  - Rotating along the **z-axis** spins the object clockwise or counterclockwise.
* **Done** saves the configuration and automatically redirects back to the [main window](#main-window).

## Light Sources Configuration Window
![LightConfiguration](https://github.com/user-attachments/assets/89ef8277-97ed-4c77-b97b-18cfc36d9602)

This section allows configuring the properties of the light sources in the scene:
* **Position** defines the **x-**, **y-**, and **z-coordinates** of the light source, determining its exact location in 3D space. _(not yet implemented)_
* **Light Intensity** controls the brightness of the light source. Higher values produce stronger lighting, while lower values create softer illumination. _(not yet implemented)_
* **Color** sets the color of the light source, which influences the overall tone and mood of the scene. _(not yet implemented)_
* **Done** saves the configuration and automatically redirects back to the [main window](#main-window).


## Result Window
![ResultWindow](https://github.com/user-attachments/assets/e8dd79b6-52fc-4e83-a43a-d6450ca2ef3a)

This section displays the rendered image along with detailed information about the rendering process:
* **Number of Rays** shows the total number of rays traced during the rendering process.
* **Number of Objects** indicates the total number of objects present in the rendered image.
* **Number of Light Sources** displays the total number of light sources used in the image.
* **Render Time** shows the total duration of the rendering process.
* **Quality** provides an assessment of the final image quality, based on the rendering settings. _(not yet implemented)_
* **Delete** deletes the rendered image.
* **Export** allows saving the rendered image as a file.


## Menu Bar

The menu bar provides the following options:

* **File**:
  - **New Scene** creates a new scene. _(not yet implemented)_
  - **Import Scene** loads an existing scene from a file. _(not yet implemented)_
  - **Save Scene** saves the current scene to a file. _(not yet implemented)_
  - **Close** closes the application window.
* **Edit**:
  - **Undo** reverts the last action. _(not yet implemented)_
* **Help**:
  - **Tutorial** provides a detailed guide to using the project. 
  - **About** provides more information about the project and its code on GitHub. [Link to GitHub Repository](https://github.com/Rayrangers/SOPR_WS24_25-Raytracers)