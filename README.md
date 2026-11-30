# EX.No.2.1  CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING
## Date:27.11.26

## AIM
To create a 3Dmodel from the given isometric drawing using fusion 360 tool. 

## REQUIREMENTS
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE

## Step 1: Sketch the body:

Click Create Sketch and choose the Front plane, the vertical plane that faces you.
Draw a 2-Point Rectangle (R) with its bottom-right corner on the origin, so it extends to the left.
Press D to dimension it: 100 wide and 60 high.
Click Finish Sketch.

<img width="1338" height="951" alt="Screenshot 2026-11-27 155531" src="https://github.com/user-attachments/assets/f0aa1a2a-e8cf-4caf-a711-7beec4846182" />


## Step 2: Extrude the body:

Select the rectangle and press E for Extrude.
Extrude it backwards by the camera depth, which the drawing gives as 35 mm.
Set Operation to New Body.

<img width="1397" height="893" alt="Screenshot 2026-11-27 155609" src="https://github.com/user-attachments/assets/c3179abd-b817-406a-b6c9-64612d6a3284" />


## Step 3: Sketch and extrude the lens:

Create a sketch on the front face of the body.
Draw a Center Diameter Circle (C) at the middle of the face, which is x = -50 and about halfway up.
Dimension it Ø50, then Finish Sketch.
Press E and extrude the circle 20 mm outward, towards you.
Set Operation to Join.

<img width="1482" height="891" alt="Screenshot 2026-11-27 155627" src="https://github.com/user-attachments/assets/c532be12-0092-4815-9809-b0170ea8134b" />
<img width="1671" height="1404" alt="Screenshot 2026-11-27 155654" src="https://github.com/user-attachments/assets/40739030-9fdd-4b20-90c9-fe5eee9164f7" />


## Step 4: Sketch the shutter button and the dial:

Create a sketch on the top face of the body. In the screenshot you are looking straight down at it, with the lens sticking out at the bottom.
Shutter button: draw a 10 × 10 square near the left end. The 15 dimension runs from the left edge of the body to the far side of the square, so the square sits 5 mm in from the left edge.
Dial: draw a Ø20 circle near the right end. Its centre is about 15 mm back from the front edge.
Click Finish Sketch.

<img width="2016" height="1170" alt="Screenshot 2026-11-27 155801" src="https://github.com/user-attachments/assets/691a250a-61cd-4124-9d47-a03f0da3a87e" />


## Step 5: Extrude the button and the dial:

Select the square and extrude it 5 mm upward, with Operation set to Join.
Select the circle and extrude it 5 mm upward, also with Join.

<img width="1705" height="1388" alt="Screenshot 2026-11-27 155824" src="https://github.com/user-attachments/assets/079c98d4-94fb-467d-b75a-dc28b64a496d" />


## Step 6: Make the prism block:

Create a sketch on the top face. Draw a rectangle for the block, 30 mm long along the camera, in the position shown in the drawing.
Extrude it 10 mm upward, with Operation set to Join.
Create a sketch on the side face of the block (Image 8 shows this view).
Draw a right-angled triangle with the Line tool (L). The slanted line runs from the top front corner of the block down to the top of the body, and the other two sides are vertical and horizontal.
Add a 45° angle dimension. This makes the triangle 10 × 10, matching the drawing.
Click Finish Sketch.
Press E and select the triangle. Set Operation to Cut and the extent to All (or use the block's width), so the front top edge of the block is removed. This leaves the 45° sloped face.

<img width="1500" height="1323" alt="Screenshot 2026-11-27 155855" src="https://github.com/user-attachments/assets/a288a279-25a9-43bf-ad2e-4bdaf916abbd" />
<img width="1827" height="1361" alt="Screenshot 2026-11-27 155950" src="https://github.com/user-attachments/assets/91e8a87c-2173-4eb3-8d08-acb0446e4dcb" />


## Step 7: Finish:

Check the model against the isometric drawing: the lens, the button, the dial and the sloped prism block.
Optionally press A to apply an Appearance, then save the design.

<img width="1521" height="1323" alt="Screenshot 2026-11-27 160006" src="https://github.com/user-attachments/assets/11ff5977-a98c-4903-82f0-6bb148b3e4a2" />

## INPUT
![image](https://user-images.githubusercontent.com/113594316/198495472-9a69edb1-f0c6-470c-b9ae-fe282fa6a678.png)

## OUTPUT
<img width="1251" height="873" alt="Screenshot 2026-11-30 155436" src="https://github.com/user-attachments/assets/74430e15-529b-4903-aab6-3184247f81f6" />



## RESULT: 
 Thus, the 3D model is created from given isometric drawing.
