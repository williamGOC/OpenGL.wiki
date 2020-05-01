# Introduction
**Open Graphics Library (OpenGL)** is a cross-language, cross-platform application programming interface (API) for rendering 2D and 3D vector graphics. The API is typically used to interact with a graphics processing unit (GPU), to achieve hardware-accelerated rendering.

This document describes how we can use OpenGL to solve problems related to physics.

# Prerequisites
* We need a C/C++ compiler, either GCC (GNU Compiler Collection)
* We need the following sets of libraries in programming OpenGL:
1. **Core OpenGL (GL)**: consists of hundreds of functions, which begin with a prefix "gl" (e.g., glColor,                     glVertex, glTranslate, glRotate). The Core OpenGL models an object via a set of geometric primitives, such as point, line, and polygon. 
2. **OpenGL Utility Library (GLU)**: built on-top of the core OpenGL to provide important utilities and more building models (such as qradric surfaces). GLU functions start with a prefix "glu" (e.g., gluLookAt, gluPerspective)
3. **OpenGL Utilities Toolkit (GLUT)**: provides support to interact with the Operating System (such as creating a window, handling key and mouse inputs); and more building models (such as sphere and torus). GLUT functions start with a prefix of "glut" (e.g., glutCreatewindow, glutMouseFunc).

## Simple example
Simple code to create an empty window. Save the following source code to a file named ```emptywindow.cpp```.
```c++
#include <GL/glut.h>  // GLUT, includes glu.h and gl.h
  
int main(int argc, char** argv) {

   glutInit(&argc, argv);                     // Initialize GLUT
   glutCreateWindow("OpenGL: EMPTY WINDOW");  // Create a window with the given title
   glutInitWindowSize(320, 320);              // Set the window's initial width & height
   glutInitWindowPosition(50, 50);            // Position the window's initial top-left corner
   glutMainLoop();                            // Enter the infinitely event-processing loop

   return 0;
}
```
To compile this file we must use
```console
groot@iron:~ g++ emptywindow.cpp -lglut
```
## State
OpenGL is implemented internally as a state machine. State can be anything from the current vertex color, the current texture that will be applied to a primitive, light and material states, fog, currently bound buffers, or render targets, etcetera. Each state value can be modified, and the current state can also be queried.

Boolean states can be enabled using the ```glEnable``` method and disabled using the ```glDisable``` method. By default all OpenGL boolean states have the value ```GL_FALSE``` (except for ```GL_DITHER``` and ```GL_MULTISAMPLE``` which have a default value of ```GL_TRUE```). A few of the important states to know about are:
* ```GL_DEPTH_TEST```: If enabled, do depth comparisons and update the depth buffer. Note that even if the depth buffer exists and the depth mask is non-zero, the depth buffer is not updated if the depth test is disabled.
* ```GL_CULL_FACE```: If enabled, cull polygons based on their winding in window coordinates. The default winding order of front-facing polygons is counter-clockwise.

There are more important states but they will be discussed in the article about texturing and lighting.

OpenGL state values can be queried using ```glIsEnabled``` or the ```glGet``` family of functions. For example, to query the currently specified color you would use the following function:
```c++
// The stored color is always 4 components even if 
// we are only concerned with the red, green, and blue components.
GLfloat currentColor[4];
glGetFloatv( GL_CURRENT_COLOR, currentColor );
```
## Primitives