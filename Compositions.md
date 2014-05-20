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

