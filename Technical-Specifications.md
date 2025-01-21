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

- ***BVH***: Bounding Volume Hierarchy, a hierarchical binary tree structure used to improve rendering performance by grouping objects to quickly eliminate large portions of the scene from intersection tests
- ***Raytracer***: Type of algorithm used to simulate the way light interacts with objects in 3D space to produce realistic-looking images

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

## System Features and Requirements

### Use Case Diagram

From the requirements [given by the customer](#product-functions), the following diagram visualizes the use cases from both the user's and developer's perspective.

### Functional Requirements

### Nonfunctional Requirements

### System Features


