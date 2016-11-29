<!---
Reference link definition
-->
[officialsite]: https://www.linuxtv.org/
[apidoc]: https://www.linuxtv.org/downloads/v4l-dvb-apis-new/index.html
[gcclink]: GCC
[ndarrayref]: https://docs.scipy.org/doc/numpy/reference/generated/numpy.ndarray.html
# Introduction

Video4Linux, or for sorter v4l, is an API and a set of drivers implementing it, for real time capture of video in Linux. There are multiple multiple usb, webcam and TV tuners supporting this API, thus making it easier for software developers to add video support to their applications. Currently, the supported version of v4l is version 2, or v4l2. For additional information you can check the [official site][officialsite] as well as the [Linux Media Subsystem Documentation][apidoc]

# Overview of chapter

For the QTec cameras, we support the v4l2 API. Thus, the features of the camera can be controlled via your applications. Not only do we support the c API, but we also provide a Python3 binding of the API, as well as the v4l2wrapper, a library that provides a simplified interface for handling all the features of the camera. In this tutorial we will go over the following:

* [Installation] (#installation)
* [Adding the wrapper to a Python3 script] (#addingchap)
* [Capture an image] (#capture)
* [Get and set controls] (#getsetctrl)
* [Streaming video] (#streaming)

For now we will only talk about using v4l2 in Python. If you wish to see how to add v4l2 to a C application, please check out the tutorial on [GCC][gcclink]


# Installation<a name="installation"></a>

On the command line run:
```Bash
apt-get update
apt-get install python3-v4l2wrapper
```

This will install the v4l2 bindings and the v4l2 wrapper. If you just want the bindings just run
```Bash
apt-get update
apt-get install python3-v4l2
```

# Adding the bindings and wrapper to a Python3 script<a name="addingchap"></a>

Adding the bindings and wrapper is as simple as:

```Python3
import v4l2
from v4l2wrapper import create_device_wrapper
```

create_device_wrapper is the function that will generate the wrapper for us. All we have to do is:

```Python3
wrapper = create_device_wrapper()
```
<!---
There are optional keyword arguments that can be used to control the behavior of the wrapper:

* reset: You can make the controls be reset on wrapper creation to the device defaults by adding the keyword reset=True
* logging_level
* v4l2_presets: If you wish to have certain control values to be set when the wrapper is created you can pass a dict with control name/value pairs. For example:
```Python3
```

When creating the wrapper you may get some warnings like:
`INFO:v4l2wrapper:Unable to reset format on wrapper initialization, disabling reset`.
There is a limitation currently in v4l2 that there can only be one application that can actively capture from the camera. If another application is capturing when the wrapper tries to connect it cannot change characteristics that are actively being used for capture, like format, framerate, etc. To remove this warning you can do one of two things

a. disable the application that is currently capturing
b. set the wrapper so it does not try to reset controls 
-->

# Capture an image <a name="capture"></a>

Capturing an image is as simple as doing the following:

```Python3
img = wrapper.capture()
```
The returned image is an [numpy.ndarray][ndarrayref], which can be used in ScyPy and OpenCV-Python, so if we want to capture an image and present it we can do this:

```Python3

```

# Get and set controls <a name="getsetctrl"></a>

Controls can be set and changed in the application by using the 'get_ctrl' and 'set_ctrl' functions. The wrapper knows the type of the control and will try to convert the input to the correct type if possible. if you type:
```
wrapper.get_ctrl
```
and hit 'tab' in the python (or ipython) terminal, you will get a complete list of all controls for which you can get the current values of. the same holds for 'set_ctrl'. Alternatively, if you wish to get an entire list of all available controls, 

# Streaming video <a name="streaming"></a>

