# SciPy

> SciPy (pronounced “Sigh Pie”) is a Python-based ecosystem of open-source software for mathematics, science, and engineering

Qtechnology cameras come preinstalled with Numpy, Matplotlib, IPython, SciPy Library and Scikit Image. They provide a great platform to try out new algorithms or do research.

The complete documentation for this ecosystem can be found at the [SciPy Website](https://www.scipy.org/docs.html)

On the standard Qtec image there is a Jupyter notebook instance running at the camera port 8888. To access it, just point your browser to the address http:://CAMERA_IP:8888 .

> On the [[First Steps]] chapter you can learn how to obtain your camera's IP.

## Skimage-tutorials

Scimage-image maintains a very comprehensive set of tutorials that you can run on the camera.

To install them on your camera do the following:

* Install git into your camera
```bash
root@qt5022-fglrx:/home/qtec# apt-get install git 
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following NEW packages will be installed:
  git
0 upgraded, 1 newly installed, 0 to remove and 0 not upgraded.
Need to get 1964 kB of archives.
After this operation, 0 B of additional disk space will be used.
Get:1 http://release.qtec.com:5022/core/cesium/qt5022-fglrx/deb/bobcat_64/ ./ git 2.7.4-r0.10 [1964 kB]
Fetched 1964 kB in 0s (9149 kB/s)
Selecting previously unselected package git.
(Reading database ... 26678 files and directories currently installed.)
Preparing to unpack .../git_2.7.4-r0.10_amd64.deb ...
Unpacking git (2.7.4-r0.10) ...
Setting up git (2.7.4-r0.10) ...
```
* Login into your camera using the qtec user
* Get the latest version of the tutorial
```bash
qtec@qt5022-fglrx:~$ git clone https://github.com/scikit-image/skimage-tutorials.git
Cloning into 'skimage-tutorials'...
remote: Counting objects: 1110, done.
remote: Total 1110 (delta 0), reused 0 (delta 0), pack-reused 1110
Receiving objects: 100% (1110/1110), 43.75 MiB | 7.03 MiB/s, done.
Resolving deltas: 100% (505/505), done.
Checking connectivity... done.
```
* Point your browser to http:://CAMERA_IP:8888
> Jupyter works much better with a modern browser, please use the latest version of google-chrome

If you followed the steps properly you will see the folder skimage-tutorials in your browser. 

Click on skimage-tutorials> 2016-scipy> 000_index.ipynb > Images are just NumPy arrays

And follow the tutorial by clicking on the ![ipytho-playn](img/ipython-play.png) button.

![ipython](img/ipython.png)

