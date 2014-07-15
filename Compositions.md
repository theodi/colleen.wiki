### Update on polygons 20140708
* each composition created in a single layer and given labels (in illustrator) of 

1. i1 through to 1XX for parents
1. children i1.1 or i5.1 (where number matches parent)
1. grandchildren i1.1.1 (where number matches parent)

* all rotated objects should be set back to 0 (horizontal) and the rotation noted and stored in the JSON
* compositions need to have a centred origin (set the artboard top-left corner in the centre of the composition)
* save as SVG [check the labels are not appended with underscores - some weird editing issues with this. You may need to edit the label and then edit it back]

###Update on polygon nodes 20140522

* a primary layout of all polygons positioned in a single illustrator doc, on a single layer
* each polygon can be named in the layer options. In here we can add ID, rotation, etc, and the values get exported in the SVG file. Characters accepted inc `: . - _` Using `"` or `{` crashed Illustrator CS5.

![yournamehere_label](https://cloud.githubusercontent.com/assets/1784280/3069243/ec54a7b6-e298-11e3-91d9-c047d665073a.png)
* format ID:x_ROTATE:num_s   where ID = polygon ranking 0 = first priority; ROTATE=num = rotation in degrees, i.e. r-38; p = p or b for polygon or bounding box; NOTES: what else! t or f for active or inactive; r=t or f for whether the shape is allowed to rotate even if starting pos r=o; 
* move to SnapSVG for rendering/importing `GB to expand on why`
* colour palettes will be stored outside of the SVG in a JSON file
* origin of group - in Illustrator move the artboard top left to the centre of the composition layout so that the SVG export gives absolute values from the centre too.

###Second approach to log polygon nodes 20140520

Each composition requires
* a primary layout of all polygons positioned in a single illustrator doc, on a single layer
* polygons labelled in priority order by using HEX values of the stroke - #000000 is premier, then #111111, etc
* a rotation amount (de-rotate any that are at an angle before SVG export)
* polygon nodes 

###First approach to log polygon nodes 20140519

* based on canvas res = 1920*1080
* origin at centre (910*540)
* all coordinates from origin
* shapes numbered in priority order

TopLeft | 
BottomLeft | 
BottomRight | 
TopRight

=======COMP_01

1

-78, -362,
-74, -166,
71, -162,
71, -355

2

94, -222,
96, -20,
291, -11,
283, -213

3

329, 38,
283, 139,
389, 191,
436, 95

4 

429, -60,
427, 35,
701, 42,
701, -54

5

24, 150,
24, 239,
143, 241,
143, 154

6

412, 203,
348, 282,
425, 352,
489, 273

7

-485, -31,
-482, 35,
-339, 40,
-337, -26

8

-388, 100,
-392, 154,
-99, 159,
-97, 103

###JSON format

{"1":[-78, -362, -74, -166, 71, -162, 71, -355],
"2":[94, -222, 96, -20, 291, -11, 283, -213],
"3":[329, 38, 283, 139, 389, 191,436, 95],
"4":[429, -60, 427, 35, 701, 42, 701, -54],
"5":[24, 150, 24, 239, 143, 241, 143, 154],
"6":[412, 203, 348, 282, 425, 352, 489, 273],
"7":[-485, -31, -482, 35, -339, 40, -337, -26],
"8":[-388, 100, -392, 154, -99, 159, -97, 103]}

![comp_01 sketch](https://raw.githubusercontent.com/theodi/colleen/master/images/comp_01.png)

