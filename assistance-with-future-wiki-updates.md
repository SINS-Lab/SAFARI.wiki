For those of you that want to add images nested into github's wiki look at performing the following:

download and install github desktop

open github desktop then Click file, clone repository, copy the URL for the github wiki repository. (This is listed on the wiki page on the right side of the screen.) Then type the directory where you would like your repository to be established locally (on your desktop/laptop). When you do this on the github wiki desktop make sure you click the URL icon!!! Next hit clone. This will make a copy of the directory for the wiki repository. Now add a folder the old fashioned windows way. (Right click hit new folder, and type the name of the folder you want to use for the images.) Next put the desired image into that folder. Then go back to github desktop hit commit to master. Then hit push to origin. This will push the image from the local location (/repository) to the online github location (repository). One key thing here is when you do clone the wiki repository for github make sure to change the name from name.wiki to namewiki or name_wiki. github does not submit changes from the github desktop with folders that have name.wiki for some reason.

Now you can check if the image was actually uploaded by deleting the wiki folder off of your computer and recloning the same wiki from the online github. After you ensure that the image is in the recloned folder you are ready to put the image in the wiki page via the following. 

Go to the wiki page, hit edit, click on the picture icon and you want to type the following base url format:

https://raw.githubusercontent.com/wiki/projectgroupname/projectfoldername/foldernameofimages/image.png

If we want to do this with a koala image picture that we are using in the shared SINS-lab directory we would do the following

https://raw.githubusercontent.com/wiki/SINS-Lab/SAFARI/images/Koala.png

This produces the following image:

 ![samurai](https://raw.githubusercontent.com/wiki/SINS-Lab/SAFARI/images/Koala.png)

Also helpful links:

https://help.github.com/en/articles/cloning-a-repository

https://help.github.com/en/articles/adding-a-file-to-a-repository-using-the-command-line#platform-windows

http://manpages.ubuntu.com/manpages/precise/man1/arm-linux-gnueabi-gfortran-4.4.1.html