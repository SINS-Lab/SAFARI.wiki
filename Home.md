
Welcome to the SAFARI wiki!

_"I am David your host, and I will be giving you the basics when it comes to running SAFARI. I am supported by my compadre in research,  Dwarven Fortress enthusiast, and chief editor Patrick Johnson, and my ever growing and knowledgeable adviser Dr. Chad Sosolik. Without further ado lets get right down to the nitty gritty"_:

**Running SAFARI**:

Programs/compilers you will need:
1. **code blocks** for windows for convenient recompiling and making sure the source works
2. python 3: https://www.python.org/downloads/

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

When you download SAFARI from **https://github.com/SINS-Lab/SAFARI/** you will find out that **safari.exe** is located in the directory: _SAFARI/Safari/bin/debug_ . You will need to copy this file and place it in the folder you wish to run your run_all.py gui. (GUI/gui stands for graphical user interface.) I compiled my data in the gui subfolder so from here on out I will explain things from running code in that subfolder. In order to have the bin/debug subfolder you will need to open up codeblocks and run Safari.cbp which is located in SAFARI/Safari. Then run and compile.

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

run_generator.py uses information from template.input. So you will need to take the file that you created from safari_gui.py and rename it to template.input. You can find this out by right clicking on run_generator.py and you should see the following:

    safio = safari_input.SafariInput('template.input')

If you do come across a running issue it could be related to which version of python you are running. I ran run_generator.py on python 2.7 and it would create an error message. However, when I ran this python code on python 3.7 it worked perfectly.

Now open run_generator.py, and click the green arrow (run). You will be asked for the following so be ready with some of your earlier information when you compiled safari_gui.py (info required to give in parentheses below. You could deviate to different energy, and angle ranges if you wanted to):

Here I did the following:
* Output base name? 788
* Energy start? 10
* Energy end? 100
* Energy step? 10
* Theta start? 55
* Theta end? 55
* Theta step? (N/A)
* Phi start? 45
* Phi end? 45

Recall that Phi is the angle of the detector left and right (azimuth) which we can't change experimentally in our chamber so we keep this constant. We can rotate the sample itself which can change phi. If we use the same value for Energy, Theta, and Phi then we will not be asked what the stepping point for that term is. Now we will have a new folder show up in our gui subfolder called runs. Inside of runs are a range of energy, theta, and phi files. which have the following format:

outputbasename_energy_theta_phi.input

ex:

788_20.0_55.0_45.0.input

Having a spread of angles would be more useful but having a range of energy values will allow us to at least look at an Intensity vs. energy plot.

Next we will look at running run_all.py. You will need to have Safari.exe inside of the folder you are running run_all.py in for this python code to work. (recall Safari.exe is located at SAFARI/Safari/bin/debug after you rand Safari.cbp.) Open run_all.py in Spyder (Python 3.7). Then click the green arrow button: run_all.py. 

You will be asked:
Number of threads? 3 

run directory? runs/10.0

The number of threads value is dependent on the number of processing cores on your computer. Each core has typically has two threads. If you have a quad core processor you want to use at most three of the cores so you could use 6 threads here. However, I have a quad core desktop that has 4 threads per core. 

(See spec: https://www.ubergizmo.com/products/lang/en_us/devices/intel-i3-2100/ )

Here I ran the input file that had 10.0 eV for the energy of the incoming ion beam. In running this program I get .data, .undata, and .param files. If you don't get these go to the folder that you have the run_all.py and type in the explorer cmd. This will bring up a command window and type: **python run_all.py** hit enter. Then you will find out what went wrong trying to run the code.

If you have problems with detect_gui.py not producing your figures after you click on one of the choices in the gui, and you get the following:

> C:\ProgramData\Anaconda3\lib\site-packages\matplotlib\figure.py:445: UserWarning: Matplotlib is currently using agg, which is a non-GUI backend, so cannot show the figure.
>   % get_backend())



 Then you may need to open detect_gui.py and switch the backend:

> #the figures in here. This requires changing the backend of the fig.show()
>
> #for more backend choices please see https://matplotlib.org/tutorials/introductory/usage.html#what-is-a-backend
>
> import matplotlib
>
> #(Qt5Agg is the backend that worked for me)
>
> matplotlib.use('Qt5Agg')
>
> import matplotlib.pyplot as plt



Installing Codeblocks: do this later as a separate page.
