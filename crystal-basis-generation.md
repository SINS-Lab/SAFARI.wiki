In the misc folder inside of SAFARI there are a few programs that allow you to generate the crystal basis, and view the crystal these programs include:
* basisgen.py
* * This generates the basis of a single unit cell of a crystal and plots the unit cell. 
* * This currently only supports FCC (Face Centered Cubic).
* * * right now that is the only type of crystals we are dealing with so we are good. 
* * This code writes to a file called basis.input the lattices of the basis unit cell. 
* * This will be called by other python code, as described below.
* * This utilizes a program called helpers.py 

* Helpers.py
* * Helpers.py helps normalize the unit cell? [from (0 0 0) to (1 1 1)]

* crystalgen.py
* * This code imports helpers.py and basisgen.py in order load a normalize unit cell then copy and paste that unit cell in order to make the crystal surface. 
* * * I think Patrick mentioned that there was a bit of a problem handling the duplicates. (When you make a copy of a unit cell and paste it right next to the original you have a single layer of extra cells. We call this layer of extra cells duplicates.)
* * dist calculates the distance of the cells and sees if it is within a tolerance of 0.5 Angstroms.
* * np.matmul() multiplies matrices and scales them appropriately.
* * axis = [# # #] is the crystal surface axes; 
* * dir = [ 0 0 1] denotes that the z axis will be pointed upwards
* * ex, ey, and ez are the rotated coordinate system in the crystal lattice system.
* * x, y, and z are the normal surface coordinates where z is upward from the surface. 
* * * Here we have ez and z aligned in the same direction. However, we need to know what the direction is relative to the surface and the lattice for the ex to x and ey to y directions.Looking down from the z axis we have the following figure:

![crystshift](https://raw.githubusercontent.com/wiki/SINS-Lab/SAFARI/images/safariimages/crystal_shift.png)

Thus what we/the code needs to do is rotate the x and y coordinate and then add the cube to the x' (=ex) and y' (=ey) crystal lattice coordinate system. 
* * Earlier code looked at the max: if the top of the basis does not fit on the surface or down then the atom/cell should not exist.

**Clearing duplicates**
After the additional cell is created and shifted over we end up with a duplicate layer of cells that look like the following.

![crystdup](https://raw.githubusercontent.com/wiki/SINS-Lab/SAFARI/images/safariimages/crystal_duplicates.png)

We don't want this extra layer because it is not a physical layer in our surface so we want to clear this out through the clear duplicates method. This method currently has a tolerance of 0.5 Angstroms. 

( in the code d = duplicate; n = counter. )


* * This code also creates three files called: culled.input, crystal.input, and crystal.xyz. 
* * This code outputs the crystal lattice in the file crystal.input
1. There is a crystal gui (Dave run code to make sure) that rotates the basis and tiles the crystal lattice accordingly. Then extends the surface to the normal surface size. There is an x,y,z offset in the crystal lattice to the 
* crystalplot.py
* * This plots the crystal in 3-D. 

* crystalview.py
* * This code utilizes crystalgen.py, basisgen.py, and particles.py. Crystalview.py writes the information into crystal.input, and does a 3D diagram of the crystal lattice.
