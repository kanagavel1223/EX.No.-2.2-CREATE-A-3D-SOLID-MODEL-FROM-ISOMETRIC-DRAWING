# EX.No.-2.2 CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING
## Date :

## AIM: 

To create a 3Dmodel from the given isometric drawing using fusion 360 tool. 

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE

### Step 1: Document Settings and Units Setup
1. Open Autodesk Fusion 360 and create a new design.
2. In the Browser panel, expand **Document Settings** and set the units to millimeters (mm).

### Step 2: Base Plate Sketch and Extrusion
1. Click **Create Sketch** and select the **Top** plane.
2. Draw the base profile using a slot or a rectangle with tangent arcs.
3. Draw two circles symmetrically along the center axis. Use the 25 mm and 50 mm grid markers shown in the reference layout.
4. Click **Finish Sketch**.
5. Select **Extrude**, choose the base profile, and set the extrusion length to the base plate thickness.

![Base plate sketch with two holes](screenshots/page-02-image-01.png)

![Base plate extrusion and vertical web profile](screenshots/page-02-image-02.png)

### Step 3: Central Vertical Web and Rib
1. Select the top face of the base plate to create a sketch, or choose a perpendicular plane.
2. Sketch a T-shaped or vertical rib profile rising from the center of the base.
3. Select **Extrude** and choose the T-profile.
4. Set the extrusion length to **32 mm** and the operation to **Join**.

![Central web and rib in the Fusion 360 model](screenshots/page-03-image-02.png)

### Step 4: Top Cylindrical Feature and Hole
1. Select the top face or create a parallel offset plane for the upper cylindrical feature.
2. Sketch two concentric circles for the ring.
3. Extrude the outer ring to the required height, then cut or extrude the inner profile through the component to create the hole.

![Concentric-circle sketch and extrusion setup](screenshots/page-04-image-01.png)

### Step 5: Apply Chamfers
1. From the toolbar, select **Modify > Chamfer**.
2. Choose **Two Distance Chamfer** or **Equal Distance Chamfer**, as appropriate for the edge.
3. Select the sharp vertical edge of the central rib or block and apply the chamfer.

![Chamfer options for the central web](screenshots/page-03-image-01.png)

### Step 6: Top Cylindrical Feature Sketch and Extrusion
1. Click **Create Sketch** and select the top face of the central web/block, or a construction plane aligned with the top feature.
2. Use the **Circle** tool to draw two concentric circles centered on the vertical centerline above the base plate.
3. Set the inner and outer diameters to the design dimensions shown in the reference.
4. Use the **Line** tool to connect the outer circle to the top edges of the base plate, aligning the lines with the shoulders.
5. Press **E** to open **Extrude** and select the enclosed ring/profile regions.
6. Set **Direction** to **One Side** and **Extent Type** to **Distance**, then enter the required extrusion height/thickness.

![Completed 3D model after feature extrusion](screenshots/page-05-image-01.png)

![Isometric view of the completed 3D model](screenshots/page-05-image-02.png)

## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198523331-05ace360-502b-4569-b9b4-31c60e3cd554.png)

## OUTPUT

![Fusion 360 drawing output with orthographic and isometric views](screenshots/page-06-image-01.png)

## RESULT: 
Thus the Experiment 2.2 has been completed successfully.


