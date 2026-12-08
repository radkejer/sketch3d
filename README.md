# Sketch3D

## What is it?
Sketch3D is a browser based 2D/3D vector drawing program. 2D vector drawn objects, "sketches", are done on work planes within a 3D context. Vertices can be moved in 2D or 3D. It is intended as a minimal baseline template for basic use or others to improve upon. It has few dependencies (eg. threejs). It is intended to be able to run locally without needing a local http file server.
![screen shot](./sketch3d.png)

## Usage
This applications produces line or edge drawings in both 2D and 3D. Import and Export of 3D DXF files is supported. A key application would be manual tracing of 3 view drawings. 3D vertices may be imported from CSV files to help with display data.

User Interface Summary:
- Import Image:  Allows image to be loaded to become a selectable display object. The opacity/transparency can be adjusted.
- Drawing Color and Point/Line Width:  The color and width are used for current selected and subsequent vector drawing objects.
- Select: Tool for neutral selection mode to get out of current drawing mode. Click on object to select. Vertices will be highlighted after object selection. An individual vertex can be selected with the left mouse button. Upon vertex selection the a translation widget will appear to allow moving the vertex with the mouse.
- Line: Tool for drawing line segments or polylines. Click on line segment start and subequent points. A tentative line displayed until next mouse click.
- Polygon: Tool for drawing polygons, works like polyline, but draws last line segment to close the polygon upon pressing Enter or Escape key.
- Circle: Tool places a circle on the drawing. The user can then mouse edit and/or move the circle.
- Rect: Tool places a rectangle on the drawing. The user can then mouse edit and/or move the rectangle.

- Mouse and Key Functions:
    Middle mouse = rotate the view
    Right mouse = pan view
    Wheel = zoom view
    Transform Gizmo mode keys: T(translate)/R(rotate)/S(scale)
    Delete Key = remove selected
    Polygon: click points, click the start to close
    Rectangle: drag corner to corner
    Circle: drag from center to the edge
    Lower right Axis Gizmo: mouse click X, Y, or Z to set the view perspective

## Dependencies
- [three js] www.threejs.org, three v0.132.2

## To-do
- Add this sketch into Modthis app
- Add text
- Add scribble tool for freehand drawing with the mouse
- Add cut and paste
- Add trim and join
- Add more selection and modification flexibility
- Add image to vector conversion

## Contributing to Sketch3D
 
* You are welcome to take this code, make your own improvements, and make it your own.


## Copyright

Copyright (c) 2026 Jerry Radke, [MIT license](./license.txt)

