# Software Requirement Specification

## Introduction

### Purpose

The purpose of this document is to outline the technical specifications for the Raytracer project developed by the "Rayrangers" team during the course of the 2024 winter semester at Technische Hochschule Ulm (THU). It contains information about the intended purpose and audience, system features and software requirements. It is intended for users as well as potential developers of the software.

### Intended Audience

- Our professor *(referred to below as "customer")* as well as other groups who took part in the course
- Any programmer or user interested in a raytracer developed from scratch for educational purposes

### Product Scope

The "Rayrangers" Raytracer is an educational piece of software which generates an image as photorealistic as possible from a 3D model made up of triangles utilizing raytracing. All components within a scene (including model entities, cameras, light sources etc.) can be specified freely by the user.

### References

The structure of this document is based on the [SRS document](https://gephi.org/users/gephi_srs_document.pdf) provided by the [Gephi Project](https://github.com/gephi). Any other references used during development can be found [here](https://github.com/Rayrangers/SOPR_WS24_25-Raytracers/wiki/References).

### Definitions and Acronyms

- ***Raytracer***: Type of algorithm used to simulate the way light interacts with objects in 3D space to produce realistic-looking images.
- ***Shader***: Component which calculates the surface color of an object based on lighting, material properties, angles, normal vectors and other factors.
- ***Ray***: A straight line of light that originates from the camera and points in a specified direction. Used to simulate the path of the light from the camera through the scene until hitting an object.
- ***TrafoMatrix***: Cumulated transformation matrix that represents the transformation of an object and its faces including translation, scaling and rotation.
- ***BVH***: Bounding Volume Hierarchy, a hierarchical binary tree structure used to improve rendering performance by grouping objects to quickly eliminate large portions of the scene from intersection tests.

## Overall Description

### Product Perspective

"Raytracer from Scratch" takes an educational approach. Rather than relying on already established libraries for raytracing, this project uses as little external libraries as possible and puts a focus towards understanding the concepts involved "from the ground up". It is not meant to be the fastest or best implementation, instead a robust and reasonably understandable basis for further expansions to the codebase should be established.

### Product Functions

The following requirements were provided by the customer:

- Import of surface models composed of triangles surface models (in .obj/.mtl format)
- Free selection of the view of the modeled object
- Free placement of point-shaped light sources
- 3D preview for view and lighting definition
- Image calculation through the use of ray tracing
- Image display on the monitor and storage in a common graphics format

### User Classes and Characteristics

- **Students:** Students may use this project as inspiration for designing their own raytracing architecture
- **Hobbyists and Enthusiasts:** Anyone with reasonably advanced Java programming skills and an interest in exploring and expanding their knowledge computer graphics
- **Contributors:** Anyone willing to contribute to the development and enhancement of this open source software

### Operating Environment

As this project is based on Java and the QtJambi GUI framework, it should be able to run on any platform supported by the JVM and QtJambi. Explicitly, the following platforms are supported:

- Microsoft Windows
- GNU/Linux
- macOS

### Design and Implementation Constraints

As many already existing raytracing applications use lower-level programming languages like C/C++/Rust etc., this project can equally benefit from the advantages of Java in regards to automatic memory management and has to work around constraints of the language like for example the inability of passing by reference *(as seen in the [HitRecord](https://github.com/Rayrangers/SOPR_WS24_25-Raytracers/blob/c494cf57e9e2efc1d38e91420b79fe45a8a7181e/raytracer/src/main/java/rayrangers/raytracer/algorithm/HitRecord.java#L183) class)*.

### User Documentation

A brief introduction of how to install and use this software can be found on [this wiki page](https://github.com/Rayrangers/SOPR_WS24_25-Raytracers/wiki/Installation-and-User-Guide).

### Assumptions and Dependencies

Both front- and backend components of "Raytracer from Scratch" are developed in Java and therefore require Java to be installed on the user’s
system. The project was developed with the OpenJDK 21. For easier cross-development across different operating systems, a predefined Docker [Devcontainer](https://containers.dev/) for Visual Studio Code based on Fedora Linux is provided in the `.devcontainer` directory. It requires Docker to be installed on the host system, either directly on Linux or by using Docker Desktop on macOS and WSL2 on Windows. If the Devcontainer is not used, version 6.8.1 of the [Qt framework](https://doc.qt.io/qt-6/get-and-install-qt.html) and Maven have to be installed manually.

## System Requirements

*Due to time constraints, not all planned features and requirements are met in the final release at the end of the semester.*

### Use Case Diagram

From the requirements [given by the customer](#product-functions), the following diagram visualizes the use cases from both the user's and developers' perspective *(in German)*.

![use_case_diagram.svg](images/use_case_diagram.svg)

### Functional Requirements

Functional requirements reflect the technical functionalities the system is supposed to fulfill. In our internal Jira ticketing system, the "Stories" reflect the requirements below.

#### User's Perspective

- As a user, I want to be able to import and export a scene.
- As a user, I want to freely choose the view of the modeled object.
- As a user, I want the scene to be rendered photo-realistically.
- As a user, I want to see how long the rendering process will take.
- As a user, I want to view the rendered image on my monitor.
- As a user, I want to be able to cancel the current rendering process.
- As a user, I want to render and display multiple images simultaneously.
- As a user, I want to have a 3D preview available.

#### Developers' Perspective

- As a developer, I want the scene to be rendered photo-realistically.
- As a developer, I would like to have access to the entire project documentation.
- As a developer, I want to extensively test my code.

#### Product Owner's Perspective

- As a product owner, I would like to have access to the entire project documentation.

### Nonfunctional Requirements

#### Usability Requirements

- As a user, I want a manual for guidance.
- As a user, I want a user-friendly interface.

#### Performance Requirements

- As a user, I want the scene to be rendered in a reasonable amount of time.

#### Safety and Security Requirements

As "Raytracer from Scratch" is an educational project, it does not have any safety or security requirements.
