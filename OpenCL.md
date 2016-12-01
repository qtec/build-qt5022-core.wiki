[openclpage]: https://www.khronos.org/opencl/
[examplelink]: https://github.com/qtec/opencl-samples
# Introduction

From the official [Khronos OpenCL page][openclpage]:

>OpenCL™ (Open Computing Language) is the open, royalty-free standard for cross-platform, parallel programming of diverse processors found in personal computers, servers, mobile devices and embedded platforms. OpenCL greatly improves the speed and responsiveness of a wide spectrum of applications in numerous market categories from gaming and entertainment to scientific and medical software.

Using OpenCL you can achieve hardware acceleration for your computation intensive tasks, using either the AMD APU or the discreet AMD GPU.

# Example

A OpenCL demo is available at the [samples repository][examplelink].

# Installation

To install the demo on the camera, do the following:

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
* Get the latest version of the demo
```bash
qtec@t5022-fglrx:~# git clone https://github.com/qtec/opencl-samples.git
Cloning into 'opencl-samples'...
remote: Counting objects: 16, done.
remote: Compressing objects: 100% (13/13), done.
remote: Total 16 (delta 3), reused 11 (delta 2), pack-reused 0
Unpacking objects: 100% (16/16), done.
Checking connectivity... done.
```
* Install the application dependencies
```bash
qtec@qt5022-fglrx:/usr/include/CL# apt-get install opencl-headers-dev
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following NEW packages will be installed:
  opencl-headers-dev
0 upgraded, 1 newly installed, 0 to remove and 592 not upgraded.
Need to get 0 B/43.5 kB of archives.
After this operation, 0 B of additional disk space will be used.
Selecting previously unselected package opencl-headers-dev.
(Reading database ... 42757 files and directories currently installed.)
Preparing to unpack .../opencl-headers-dev_1.2-r7.12_all.deb ...
Unpacking opencl-headers-dev (1.2-r7.12) ...
Setting up opencl-headers-dev (1.2-r7.12) ...
```

* Navigate to the folder and run make
```bash
qtec@qt5022-fglrx:cd opencl-samples/i420
qtec@qt5022-fglrx:~/opencl-samples/i420# make
```

* There should be a binary created after compilation, you can now run the demo
```bash
qtec@qt5022-fglrx:~/opencl-samples/i420# ./i420-8 
Done
Malloc data structs
Initialize context
Found 2 GPUs
Using GPU 0
Creating program
Running computation for 100 times
Computation complete
```

You can use the '-g' option to run the demo on the discreet GPU if there is one installed on the system.
