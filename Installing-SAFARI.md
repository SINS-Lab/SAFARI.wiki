# Safari Installation

-    Install mingw-get
-    use mingw-get to install gnu FORTRAN compiler: mingw32-gcc-fortran-bin, mingw23-base-bin
-        Install to <*>\MinGW folder
-    Add <*>\MinGW\bin to the path
-    Install Codeblocks - you will need the Codeblocks that has the MinGW compiler option - unselect MinGW compiler suite
-    Run Codeblocks, should find the Fortran compiler from mingw

The above works fine on Windows 10. IF you have windows 7 you will have some problems. 
You will want to install MinGW on the desktop temporarily. After Codeblocks is installed
then put the MinGW folder into the Codeblocks directory. If you have 32 bit its just
in program files. if you have 64 bit you will want to install Codeblocks in the (x86)
directory area. 



# In order to run detect_gui and safari_gui, install the following modules: (Use the command prompt)

-    run `pip install pyqt5`
-    run `pip install scipy`
-    run `pip install matplotlib`
