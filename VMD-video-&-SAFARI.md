This section will contain how to obtain a video that displays the trajectory chosen on impact plot. This is useful for seeing what trajectories are occurring in the intensity vs energy plot that is obtained in SAFARI after running the detect_gui.py code.

First go to where you have your SAFARI runs, and then open up your program you are using to run the python code. I used an Ubuntu OS so I just used the command line:

-------------------------------------
-> python3 detect_gui.py
-------------------------------------


insert picture of detect_gui.py here***

Where:
input file name - allows you to choose which file you want to get the spectrum of data (

spectrum - loads the selected input file

run all - loads all files that are select-able in the input file name drop down menu.
 DO NOT PRESS THIS BUTTON IF YOU HAVE TOO MANY FILES!!!


clear - clears up memory after having multiple plots open.

close -closes detect_gui.py
(you can also close detect_gui.py the old fashioned way by clicking on the x at the top right of the gui.)

Next click on a file you want to look at the spectrum for. Here I will choose ![equation](https://latex.codecogs.com/gif.latex?Na%5E&plus;) ion scattering at 100 eV at ![equation1](https://latex.codecogs.com/gif.latex?%5Ctheta) = 45 degrees with respect to the surface normal of a Au (788) surface and a ![equationphi](https://latex.codecogs.com/gif.latex?%5Cphi) angle of 110.0 degrees, and click spectrum. 

Once you have clicked spectrum the following GUI will appear.

insert picture of safari_spectrum_gui.png***

Here is where you can look at the Intensity vs Energy plot. This is useful for finding where you have different trajectories for a calculated k factor. Now that we have an idea of where a trajectory occured at this angle and energy initial scattering value, next let's look at the impact plot. So click on impact plot. This will provide the following GUI:

insert picture of impact plot***

Where the first colorbar from the left is the relative positions of the surface atoms. The yellow indicates the topmost layer of surface atoms, and the purple indicates the lowest layer of surface atoms. In this plot we see more yellow to the left side and more purple on the right side. This indicates a stair stepped down scattering where the ions come in from the left and scatter down the step. This is indicated by the figure below.

***insert picture of down step scattering***

Where the color scheme for the surface atoms is the same form as the impact plot for the surface atoms.

Now that we have the impact plot we have a choice of how we want to display the video. If one does a single left click a red plus cursor hovers over the atom/ion you clicked on. If you double left click that atom/ion you see a normal colored video using the VMD software. Meanwhile if you do a double right click you get at a VMD video that displays the nearest surface atoms highlighted when the ion is coming through and scattering off of the surface. When you do shift + left click on your mouse you can see what surface atoms are affected in the VMD video. 

Now that we have started the VMD video, next we will get into a few of the specs in order to edit the video the way we want it, and save it as a video file.

Here I clicked on a channel double zigzag as indicated by the surface atoms in a peach color. (shift + left click)
This displays the following video/image:

insert video/image of the trajectory***

Where you can change your positioning in x-y-z space by clicking and dragging your mouse around the screen. Meanwhile the controller of the video that you see is a small gui located next to the video that looks like:

insert image of controller gui***





