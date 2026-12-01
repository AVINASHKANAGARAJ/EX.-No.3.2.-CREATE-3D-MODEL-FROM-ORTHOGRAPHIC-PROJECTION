# EX No.3.2. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE: 25-11-2026
## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
STEP 1: Start a new design
Run Autodesk Fusion 360 and create a new design file. Confirm that the Design workspace is 
active, the Solid tab is selected, and the document units are millimetres (mm), because all 
dimensions in the orthographic views are in mm.

STEP 2: Create a sketch and choose the plane
On the Solid tab, click Create Sketch and pick the plane in which the view has to be drawn; for 
instance, choose the Front plane to draw the front view. The chosen plane fixes the direction of 
sketching and of the later extrusion, so it must agree with the orientation of the orthographic 
view.

<img width="582" height="514" alt="image" src="https://github.com/user-attachments/assets/e70f8fa8-958a-4a38-a7ed-8250b177cd33" />

STEP 3: Draw the profile with the sketch tools
Open the Create menu in the Sketch tab and draw the required shape using tools such as Line, 
Rectangle, Circle, Arc and Polygon. To draw a line, click its starting point and then its ending 
point; if the end point is dragged, the segment becomes an arc. For rectangular shapes, go to 
Rectangle and choose 2-Point, 3-Point or Center Rectangle, then type the width and height into 
the dimension boxes.

<img width="402" height="639" alt="image" src="https://github.com/user-attachments/assets/9b8807ef-62c8-41b1-9586-4ddb25691dd1" />
<img width="719" height="392" alt="image" src="https://github.com/user-attachments/assets/8841a279-0ac4-4bd3-a481-4e4877012f2d" />
<img width="618" height="402" alt="image" src="https://github.com/user-attachments/assets/22f86cf0-d8f6-417d-88b0-607fa3ccdf1f" />

STEP 4: Modify the sketch with the editing tools
Edit the sketch using the Modify tools such as Trim, Extend, Break, Fillet, Offset and 
Move/Copy. For Trim (shortcut T), hover over the extra portion of the curve to see a preview, 
then click it to remove it up to the nearest intersecting curve. Fillet rounds off corners, while 
Mirror or Move/Copy repeats or repositions features.
<img width="585" height="303" alt="image" src="https://github.com/user-attachments/assets/b8fee8c8-9c76-4ee9-a872-4f9aad879191" />

STEP 5: Add constraints and dimensions
From the Constraints menu, apply constraints such as Coincident, Tangent, 
Horizontal/Vertical, Equal and Concentric so that the sketch elements stay connected exactly as 
in the given view. After that, use Sketch Dimension (shortcut D) to enter the dimensions of the 
orthographic projection and make the sketch fully defined.
<img width="627" height="440" alt="image" src="https://github.com/user-attachments/assets/68c61bc3-149b-49a2-95dc-c4f665a39b15" />

STEP 6: Verify the sketch dimensions
Choose Inspect and then Measure to check the sketch dimensions. Compare every measured 
value with the given orthographic projection and correct any mismatch before going further.
<img width="414" height="509" alt="image" src="https://github.com/user-attachments/assets/46214b7b-ada5-4bdd-92f7-fabba9442d8c" />

STEP 7: Close the sketch
When the sketch is complete, click Finish Sketch on the right end of the toolbar to confirm it 
and leave sketch editing mode. The sketch then appears under Sketches in the Browser and is 
ready to be used for 3D operations.
<img width="669" height="219" alt="image" src="https://github.com/user-attachments/assets/ab31e0a2-8dc2-49de-94f3-3c905cb2ab14" />

STEP 8: Extrude the sketch to form the 3D model
On the Solid tab, open the Create menu and click Extrude (shortcut E). Select the closed profile, 
type the extrusion distance obtained from the other views, set the direction and the operation 
(New Body, Join or Cut), and press OK. The 2D sketch is thereby turned into a 3D model
## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198823540-38a1b79a-1f68-4876-add9-adf59b98b386.png)

STEP 9: Finish and refine the model
Use the Modify menu on the Solid tab (Press Pull, Fillet, Chamfer, Shell, Combine, etc.) to 
adjust faces, round edges, and add or remove material. Repeat the sketch and extrude steps for 
every remaining feature until the model agrees with all the given views.
<img width="340" height="560" alt="image" src="https://github.com/user-attachments/assets/98cdd779-8d40-4ab5-a897-68950be6b13f" />

STEP 10: Prepare the drawing sheet
Once the model is complete, choose Drawing > From Design from the workspace menu. Select 
ISO as the standard, mm as the unit and a suitable sheet size, then place the views so that the 
model is converted into a drawing sheet following the ISO standard.

## OUTPUT:
<img width="1113" height="766" alt="3 2" src="https://github.com/user-attachments/assets/7c7cda0a-67bb-42e6-acf3-f7cafbe93094" />

## RESULT:
Thus, 3D model is created from orthographic projection.



