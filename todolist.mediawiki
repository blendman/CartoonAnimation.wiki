**General information**

Name : Cartoon  ! (animation)
Dev : Blendman

Current Public version (beta) : 0.13
Date : 09/04/2016

Current Dev version (beta) : 0.15
Date : 13/04/2016


**I) Todolist**

AR = to be changed or improved

■  creation  / shape tools

ok 0.01 - complexe shape
ok 0.03 - add/delete pt
ok 0.07 - circle/ellipse
ok 0.07 - rectangle/ square
ok 0.08 - line
ok 0.08 - curve
ok 0.09 - text
ok 0.09 - image
- round rectangle / square
- free drawing line
??? - other shape : triangle, start, polygon

■ Transformations
ok 0.03 - move shape 
ok 0.03 - add or delete shape
ok 0.04 - scale shape 
ok 0.05 - Rotate shape 
ok 0.07 AR - add offset for rotation & scale
ok 0.07 AR - rotation by center/offset
ok 0.08 - merge objet file : to add new object
ok 0.15 - move pts selected (several)
- scale by centre/offset
- insert a pt between two points

■ UI (toolbar)
ok 0.06 - pan
ok 0.06 - zoom
ok 0.10 AR - offset : origin, cursor, center, selection
ok 0.10 - snap, snapX, snapY

■ File 
ok 0.05 - merge shape file 
ok 0.03 - save
ok 0.03 - saveAs
ok 0.04 AR - export image (object selected only)
ok 0.10 - export scene (camera x,y,w,h)
ok 0.12 - Export pb command processus
- Import pb command processus (?)
- Import SVG
- Export SVG
- save images sequence of animation (from start to end frame) in png, jpg
- export animation in AVI (?)
- export option : size in %
- export option : all
- export option : selected object only
- export option : by shape
- export option : start - end frame for export (use the animation start /end or custom)


■ Edit
ok 0.07 - Copy / paste shape
ok 0.08 - select all shapes, deselect all shapes
ok 0.14 - set shape to bottom
ok 0.14 - set shape to top
ok 0.14 - set shape to origin
ok 0.14 - set shape to cursor

■ options
ok 0.09 - load options
ok 0.09 - save options
ok 0.13 - background color
ok 0.13 - background checker

■ window (interface)
ok 0.01 - drawing (& shapekey)
- animation (dope sheet, lna)
- scene
- sequences
- compositing

■ layers (object)
ok 0.10 - ui layer
ok 0.10 - layer hide
ok 0.10 - layer LOCK
ok 0.10 - layer ADD
ok 0.10 - layer del
ok 0.10 - layer move up, down
ok 0.13 - layer position (X,Y)
ok 0.13 - layer size (w,h)
ok 0.13.5 AR - layer alpha
- layer typ ???  (vector, camera, light, fx, image parameters, particles, sounds)  ???
- merge with bottom object-layer
- merge all objects
- merge all visible
- duplicate layer
- send object to library (bank)
- layer parenting (to another object)
- fix object to camera

■ text shape
ok 0.09 - change text
ok 0.09 - change font

■ Image 
ok 0.07 - image tool 
ok 0.07- image alpha
ok 0.13.5 - image repeat
ok 0.13.5 - image w,h
ok 0.13.5 AR - image x,y
ok 0.14 - change image

■ Shape parameters
ok 0.04 - add path style  : filled, line, dash, dot
ok 0.11 - Hide
ok 0.11 - lock
ok 0.11 - linked shape
ok 0.12 - closepath
- gradient color
- global Style/color  for shape
- joint 2 shapes in 1
- separate the shape in several shapes
- parenting : set parent from shape

■ point parameter (for line, curve, complex shape)
ok 0.15 - set point hard
ok 0.15 - set point smooth 

■ Style/ FX
ok 0.06 - btn add  fx
ok 0.06 - style : filled, line, dash, dot
ok 0.06 - color, alpha, x,y
ok 0.06 AR - depth 
ok 0.06 - depth back/front
ok 0.06 - export selected Fx chanel 
ok 0.07 - file : save/load avec Fx
ok 0.07 - scale
ok 0.07 - preset save
ok 0.13 - preset load
- preset add
- size w,h
- global color for fx
- Gradient color fx
Premade fx : (?)
- stroke, size, back/front
- shadowExt, size, color, back/front
- reflet (rond ?), size, color, position, forme
- copy, paste Fx parameters
- save Fx (all parameters)
- clip : fx only draw in first shape

■ Timeline
ok 0.13.5 - buttons play, next, prev, currentframe, start/end frame, fps
- canvas time & key
- keyframe visible
- select keyframe
- move keyframe
- delete keyframe
- add keyframe automatic / manual
- copy/paste keyframe

■ Animation
ok 0.13.5 - play system & preview animation (no interpolation)
- preview animation with interpolation
- we can add keyframe
- we can move keyframes
- we can change shape parameters and animate it
- key interpolation
- animation move object / shape
- animation rotate (object / shape)
- animation scale (object / shape)
- animation transformation option (cursor / bouding box / origin)


■ Network
?? - add a netwrok feature, for render farm or other cool possibility 
?? - work together on the same file ? Share file for team ??


**II) BUGS**

? -  when clic on nothing, it select the first shape mouse meet (really a bug or a feature ?)
- layer : w & h : not at the good position with view\x - y
- rotation doesn't work with : circle,box, line,curve,text, image
