In the misc folder inside of SAFARI there are a few programs that allow you to generate the crystal basis, and view the crystal these programs include:
* basisgen.py
* * This generates the basis of a single unit cell of a crystal. This currently only supports FCC (Face Centered Cubic), and right now that is the only type of crystals we are dealing with so we are good. This utilizes a program call helpers.py which helps normalize the unit cell? This code writes to a file called basis.input the lattices of the basis unit cell. 
* crystalgen.py
* * This code imports helpers.py and basisgen.py in order to copy and paste the unit cells to make the crystal surface. I think Patrick mentioned that there was a bit of a problem handling the duplicates. (When you make a copy of a unit cell and paste it right next to the original you have a single layer of extra cells.)
* * This code also creates three files called: culled.input, crystal.input, and crystal.xyz. 
* crystalplot.py
* * This plots the crystal in 3-D. 

* crystalview.py
* * This code utilizes crystalgen.py, basisgen.py, and particles.py. Crystalview.py writes the information into crystal.input, and does a 3D diagram of the crystal lattice.
