<!---
Reference link definition
-->
[officialsite]: https://www.linuxtv.org/
[apidoc]: https://www.linuxtv.org/downloads/v4l-dvb-apis-new/index.html
[gcclink]: GCC
[ndarrayref]: https://docs.scipy.org/doc/numpy/reference/generated/numpy.ndarray.html
[gwtlink]: GWT
# Introduction

Video4Linux, v4l in short, is an API and a set of drivers implementing it, for real time capture of video in Linux. There are multiple USB devices, webcam and TV tuners supporting this API, thus making it easier for software developers to add video support to their applications. Currently, the supported version of v4l is version 2, or v4l2. For additional information you can check the [official site][officialsite] as well as the [Linux Media Subsystem Documentation][apidoc]

# Section Overview

For the Qtechnology cameras, we support the v4l2 API. Thus, the features of the camera can be controlled via your applications. Not only do we support the C API, but we also provide a Python3 binding of the API, as well as the v4l2wrapper, a library that provides a simplified interface for handling all the features of the camera. In this tutorial we will go over the following:

* [Installation] (#installation)
* [Adding the wrapper to a Python3 script] (#addingchap)
* [Capture an image] (#capture)
* [Get and set controls] (#getsetctrl)
* [Streaming video] (#streaming)
* [Conclusion] (#conclusion)

For now we will only talk about using v4l2 in Python. If you wish to see how to add v4l2 to a C application, please check out the tutorial on [GCC][gcclink]


# Installation<a name="installation"></a>

On the command line run:
```bash
apt-get update
apt-get install python3-v4l2wrapper
```

This will install the v4l2 bindings and the v4l2 wrapper. If you just want the bindings just run:
```bash
apt-get update
apt-get install python3-v4l2
```

# Adding the bindings and wrapper to a Python3 script<a name="addingchap"></a>

Adding the bindings and wrapper is as simple as:

```Python
import v4l2
from v4l2wrapper import create_device_wrapper
```

create_device_wrapper is the function that will generate the wrapper for us. All we have to do is:

```Python
w = create_device_wrapper()
```
<!---
There are optional keyword arguments that can be used to control the behavior of the wrapper:

* reset: You can make the controls be reset on wrapper creation to the device defaults by adding the keyword reset=True
* logging_level
* v4l2_presets: If you wish to have certain control values to be set when the wrapper is created you can pass a dict with control name/value pairs. For example:
```Python
```

When creating the wrapper you may get some warnings like:
`INFO:v4l2wrapper:Unable to reset format on wrapper initialization, disabling reset`.
There is a limitation currently in v4l2 that there can only be one application that can actively capture from the camera. If another application is capturing when the wrapper tries to connect it cannot change characteristics that are actively being used for capture, like format, framerate, etc. To remove this warning you can do one of two things

a. disable the application that is currently capturing
b. set the wrapper so it does not try to reset controls 
-->

# Capture an image <a name="capture"></a>

Capturing an image is as simple as doing the following:

```Python
img = wrapper.capture()
```
The returned image is an [numpy.ndarray][ndarrayref], which can be used in ScyPy and OpenCV-Python, so if we want to capture an image and present it we can do this using e.g. the PIL library:

```Python
from PIL import Image
from v4l2wrapper import create_device_wrapper

w = create_device_wrapper()
npimg = w.capture()
#this is format specific, you may need to change 'RGB' to e.g. 'BGR'
pilimg = Image.fromarray(npimg, 'RGB')
pilimg.show()
```

# Get and set controls <a name="getsetctrl"></a>

Controls can be set and changed in the application by using the 'get_ctrl' and 'set_ctrl' functions. The wrapper knows the type of the control and will try to convert the input to the correct type if possible. if you check the name space of the wrapper (this can be done by either the variable followed by a period '.', so 'wrapper.' and pushing 'tab' twice, or you can type 'dir(wrapper)'), you will see that there are a series of functions with certain standard prefixes. these are:

* get_ctrl_"control name", set_ctrl_{control name}: These are the most standard controls, used for getting and setting valraibles like integers and strings. If you input a value that does not fit the type of the control, the wrapper will try and convert it into the correct format.
* turn_on_<control name>, turn_off_<control name>, switch_<control name>: These replesent switches, that can either be on or off. There is also a utility function for inverting the control value.
* select_<control name>_<selection name>: These represent a menu of possible options. running one of these functions will change the specific menu to the selected value.

Alternatively, if you wish to get an entire list of all available controls, you can do:

```Python 
w.pprint_ctrls() 
```
This will give you an entire list of the controls, their type, minimum, maximum and default values.

As a note, there is a UI in [GWT][gwtlink] for manipulating v4l2 controls, which is more useful if the user wishes to change values on the fly.

# Streaming video <a name="streaming"></a>
As we saw before, we can capture images from the device via the `capture()` function. Video is a similar task as it is nothing more than capturing a series of images in succession at a certain rate. However, the capture function is not as efficient at performing such a task, since it is slow, due to a) having to calculate formatting information per capture and b) requiring to perform additional copies in order to retrieve the image from the device. The v4l2 API takes care of this by providing a streaming capability for video capture. Below is a simple python3 script that performs capture and presentation using opencv to output the image to the screen:

```Python
import v4l2, cv2
from v4l2wrapper import create_device_wrapper

w = create_device_wrapper()

w.apply_format(1024,720,v4l2.V4L2_PIX_FMT_BGR24)
w.set_fps(30)
w.request_buffers(3)
w.stream_on()

streaming = True
while streaming:
  buf = w.get_formatted_frame()
  cv2.imshow('image',buf)
  if cv2.waitKey(1) != -1:
    break

cv2.destroyAllWindows()
w.stream_off()

```


# Conclusion <a name="conclusion"></a>
