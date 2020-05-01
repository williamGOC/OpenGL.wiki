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
There are also functions to query the state of boolean parameters using ```glGetBooleanv``` and in this case the returned parameter will be either ```GL_FALSE``` for any value that is 0 and ```GL_TRUE``` for any value that is anything other than 0.

To query integer, or double state parameters, you would use the ```glGetIntegerv```, or ```glGetDoublev``` methods. 
## Primitives
Before we begin with the rendering code, I want to make a formal definition of what a “primitive” is in OpenGL. OpenGL has support for 10 different primitive types.

When we use immediate mode to draw primitives, we always begin our primitive list with a call to glBegin and our primitive list is always terminated with a call to glEnd. The parameter that is passed to glBegin determines the type of primitive we want to draw and it can be one of the following values:
* ```GL_POINTS``` treats each vertex as a point that will be rendered to the screen. Points will always be drawn the same size irrelevant of their distance to the camera determined by the value specified by the glPointSize(GLfloat size) method. The standard size for points is 1.
* ```GL_LINES``` treats each pair of vertices as separate line segments. You must specify at least 2 vertices for a line to be drawn.
* ```GL_LINE_STRIP``` will draw an open connected series of lines where each vertex is connected by a line segment. The last vertex specified will not be automatically connected to the first vertex.
* ```GL_LINE_LOOP``` will draw a closed connected series of lines where each vertex is connected by a line segment. The last vertex will be automatically connected to the first vertex in the list.
* ```GL_TRIANGLES``` treats each triple set of vertices as a single triangle. Individual triangle primitives will not be connected.
* ```GL_TRIANGLE_STRIP``` will draw a connected group of triangles. For each additional vertex after the 3rd, the triangle is closed by adding an edge from the to the vertex.
* ```GL_TRIANGLE_FAN``` is useful for drawing circles with any number of vertices where the first vertex is the central vertex that is used to connect all additional vertices in the list.
* ```GL_QUADS``` is used to draw a set of separated quadrilaterals (4-vertex polygons).
* ```GL_QUAD_STRIP``` is used to draw a set of connected quadrilaterals.
* ```GL_POLYGON``` is used to draw a closed (convex) polygon from any number of vertices.

An example of using each primitive type is shown in the image below.

<p align="center">
  <img src="https://user-images.githubusercontent.com/37045478/80782597-366bd280-8b4d-11ea-86c4-0ad519fe3393.png">
</p>