This section will contain how to obtain a video that displays the trajectory chosen on impact plot. This is useful for seeing what trajectories are occurring in the intensity vs energy plot that is obtained in SAFARI after running the detect_gui.py code.

First go to where you have your SAFARI runs, and then open up your program you are using to run the python code. I used an Ubuntu OS so I just used the command line:

-------------------------------------
-> python3 detect_gui.py
-------------------------------------

![detectnow](https://raw.githubusercontent.com/wiki/SINS-Lab/SAFARI/images/safariimages/safaridetect.png)

Where:
input file name - allows you to choose which file you want to get the spectrum of data.

spectrum - loads the selected input file

run all - loads all files that are select-able in the input file name drop down menu.
 DO NOT PRESS THIS BUTTON IF YOU HAVE TOO MANY FILES!!!


clear - clears up memory after having multiple plots open.

close -closes detect_gui.py
(you can also close detect_gui.py the old fashioned way by clicking on the x at the top right of the gui.)

Next click on a file you want to look at the spectrum for. Here I will choose ![equation](https://latex.codecogs.com/gif.latex?Na%5E&plus;) ion scattering at 100 eV at ![equation1](https://latex.codecogs.com/gif.latex?%5Ctheta) = 45 degrees with respect to the surface normal of a Au (788) surface and a ![equationphi](https://latex.codecogs.com/gif.latex?%5Cphi) angle of 110.0 degrees, and click spectrum. 

Once you have clicked spectrum the following GUI will appear.

![spectrumsafari](https://raw.githubusercontent.com/wiki/SINS-Lab/SAFARI/images/safariimages/safari_spectrum_gui.png)

Here is where you can look at the Intensity vs Energy plot. This is useful for finding where you have different trajectories for a calculated k factor. Now that we have an idea of where a trajectory occured at this angle and energy initial scattering value, next let's look at the impact plot. So click on impact plot. This will provide the following GUI:

![impactit](https://raw.githubusercontent.com/wiki/SINS-Lab/SAFARI/images/safariimages/safari_impact_plot_gui.png)

Where the first colorbar from the left is the relative positions of the surface atoms. The yellow indicates the topmost layer of surface atoms, and the purple indicates the lowest layer of surface atoms. In this plot we see more yellow to the left side and more purple on the right side. This indicates a stair stepped down scattering where the ions come in from the left and scatter down the step. This is indicated by the figure below.

![stairing](https://raw.githubusercontent.com/wiki/SINS-Lab/SAFARI/images/safariimages/impact_stair_down.png)

Where the color scheme for the surface atoms is the same form as the impact plot for the surface atoms.

Now that we have the impact plot we have a choice of how we want to display the video. If one does a single left click a red plus cursor hovers over the atom/ion you clicked on. If you double left click that atom/ion you see a normal colored video using the VMD software. Meanwhile if you do a double right click you get at a VMD video that displays the nearest surface atoms highlighted when the ion is coming through and scattering off of the surface. When you do shift + left click on your mouse you can see what surface atoms are affected in the VMD video. 

Now that we have started the VMD video, next we will get into a few of the specs in order to edit the video the way we want it, and save it as a video file.

Here I clicked on a channel double zigzag as indicated by the surface atoms in a peach color. (shift + left click)
This displays the following video/image:

![trajectingit](https://raw.githubusercontent.com/wiki/SINS-Lab/SAFARI/images/safariimages/VMD_channel_double_zig_zag.png)

Where you can change your positioning in x-y-z space by clicking and dragging your mouse around the screen. Meanwhile the controller of the video that you see is a small gui located next to the video that looks like:

![mainvideoswitch](https://raw.githubusercontent.com/wiki/SINS-Lab/SAFARI/images/safariimages/VMD_main_controller.png)

If you do not like the size of the surface atoms and scattered atom/ion then you will need to go to graphics from this controller gui. 

           Graphics_> Representation...

This will display Graphics Representation gui as displayed below:

![graphit](https://raw.githubusercontent.com/wiki/SINS-Lab/SAFARI/images/safariimages/VMD_graphics_representation.png)


Here I make the particles smaller to a sphere scale of 0.6, and I increase the sphere resolution to 14. I do the scaling so that way it is easier to see the ion interacting with the surface atoms. Meanwhile I increase the resolution in order for the surface atoms and ion/particle looks to look more like spheres. Once you have the desired sphere scale and resolution click apply.

I made the change this way because if you go to drawing method and change the method from VDW to beads sometimes not all of the atoms will be scaled correctly. 

Next hit close.

Now that we have a better idea of scaling the atoms and ion, next let's look at changing the color of the surface atoms and the ion.

From the VMD Main, VMD controller gui, click:
     graphics -> Colors... 

This will display the following color controller gui:

insert color control gui***

Now if you want to change the particle's color click:
     Name (located under categories)
Then go to Names and click:
     N
Next go to colors and click on the desired color you want for the ion. Once you have clicked on your color for the ion, you want to click on the desired color for your surface atoms. In order to do this click:
    Name -> A -> click desired color

If you want to have the surface atoms that show a different color after interacting with the ion you will need to do the following:
    Name -> X -> click desired color

Now that you have the desired colors for your atom and ion click close. Next let's turn our attention to generating the video. From the Main VMD gui click:
    Extension -> visualization -> movie maker

Doing so produces the following gui

![movie](https://raw.githubusercontent.com/wiki/SINS-Lab/SAFARI/images/safariimages/VMD_movie_generator.png)


Next you want to set the working directory to the folder you wish to save the video inside. click:

     Set working directory -> click on the folder you want to have your video saved -> Ok

Now that we have the correct directory that we want to save the video in, next let's change the name of the video file that we wish to save. In order to do this go to the white box next to name and type in the name of the desired video file name. On the other hand rotation angle doesn't do anything when we are saving the movie file in trajectory mode (we set this part in the next few steps). Meanwhile if we change the trajectory step size this changes how fast our video will run for. If we increase trajectory step size from 1 to 5 we will be dividing the total time (here 41 seconds) by the trajectory step size (5) so we get a video total of 8 seconds. 

In order to get a video of the trajectory of the ion scattering from the surface click:
      Movie settings -> trajectory

If you want a decent format that will output as a video file click:
      format -> MPEG-1(ffmmpeg)

After completing the above steps go to the VMD movie generator gui and click:
      make movie

This will compile the movie in your chosen directory. Enjoy.
