
Welcome to the SAFARI wiki!

_"I am David your host, and I will be giving you the basics when it comes to running SAFARI. I am supported by my compadre in research,  Dwarven Fortress enthusiast, and chief editor Patrick Johnson, and my ever growing and knowledgeable adviser Dr. Chad Sosolik. Without further ado lets get right down to the nitty gritty"_:

**Running SAFARI**:

Programs/compilers you will need:
1. **Anaconda/Spyder** for Windows/MAC
2. **code blocks** for windows
3. python 2/3 and Fortran compiler (gfortran works) for Ubuntu


code you will need to run the basics of SAFARI:
1. **safari_gui.py**
     - safari.input
     -filename.input associated with the run
     -sample_mod.input
     -template_mod.input
2. **run_generator.py**
3. **run_all.py**
4. **detect_gui.py**
      - **safari.exe**

Right now we will assume that all programs have been installed, you have the required code in your SAFARI directory, and you are working on a windows 7/10 computer. 

When you download SAFARI from **https://github.com/SINS-Lab/SAFARI/** you will find out that **safari.exe** is located in the directory: _SAFARI/Safari/bin/debug_ . You will need to copy this file and place it in the folder you wish to run your guis in. (GUI/gui stands for graphical user interface.) I compiled my data in the gui subfolder so from here on out I will explain things from running code in that subfolder. 

Open up Anaconda Navigator, and install Spyder. Then click launch Spyder. Next click open and go to where you placed your safari_gui.py. click open. Then click the green arrow (/run). This will pop up a gui that looks like the following:


This is where you set the initial parameters for the surface, the in coming ion beam, and the detector. For a very basic run that already has a crystal lattice specified with directions you can edit the initial Energy, azimuth angle, and phi angle.  You can also edit the incoming ion (projectile mass) and symbol, but I kept it the same with 22.989 amu which is a Sodium (Na) ion beam. One base example of initial values to use is:

E_{0} = 100.0 (eV); \theta_{0} = 55.0 (degrees); \phi_{i} = 45.0 (degrees)
E_{min} = 0.5 (eV); E_{max} = 100.0 (eV); E_{res} = 1.0 (eV)
ang_{res} = 5.0 (degrees); grid scat chosen

This is displayed in the safari_gui.py like the following:

![safgui](https://raw.githubusercontent.com/wiki/SINS-Lab/SAFARI/images/safariimages/safari_gui_image.png)

Then click run. This will create the input file based on these and the other parameters in the gui. This input file is made of a time date stamp of the following format:
* **20190402_185344.input**
* (yearmonthday_hourminutesecond.input)
* (This might make 20190402_185344.data, 20190402_185344.undata, and 20190402_185344.param files as well. )
  
This name is also updated in the safari.input file. but this is a garbage name so change it to something else. Like for what you chose for the crystal direction parameter: [7 8 8 ]. Thus I change this to 788.input. This also needs to be changed in the safari.input file. If you have the data, undata, and param files doe the same thing here. This naming convention using the crystal face will help us keep track of energy, theta, and phi ranges we do later in the compiling. If you want to look at changing the basis of the crystal you will look at running crystalgen, crystalplot, crystalview, and basisgen.py. Right now basisgen.py only supports FCC which is all we have right now.

Next close safari_gui.py. (you might get: An exception has occurred, use %tb to see the full traceback. Don't worry about that and continue with the other code.)

run_generator.py uses information from template.input. So you will need to take the file that you created from safari_gui.py and rename it to template.input.

Now open run_generator.py, and click the green arrow (run). You will be asked for the following so be ready with some of your earlier information when you compiled safari_gui.py (info required to give in parentheses below. You could deviate to different energy, and angle ranges if you wanted to):
* Output base name? 
* Energy start? (E_{min} )
* Energy end? (E_{max})
* Energy step? (E_{resolution})
* Theta start? (Theta_{initial})
* Theta end? (Theta_{final})
* Theta step? (Angular_{resolution})
* Phi start?
* Phi end?

Recall that Phi is the angle of the detector left and right (azimuth) which we can't change experimentally in our chamber so we keep this constant. We can rotate the sample itself which can change phi. If we use the same value for Energy, Theta, and Phi then we will not be asked what the stepping point for that term is.



Installing Codeblocks: do this later as a separate page.
