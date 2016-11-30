# Introduction

Taken from the GStreamer [main page](https://gstreamer.freedesktop.org/):

>What is GStreamer?
>
>GStreamer is a library for constructing graphs of media-handling components. The applications it supports range from simple Ogg/Vorbis playback, audio/video streaming to complex audio (mixing) and video (non-linear editing) processing.
>
>Applications can take advantage of advances in codec and filter technology transparently. Developers can add new codecs and filters by writing a simple plugin with a clean, generic interface.

GStreamer is released under the LGPL.

For more information you can go [here](https://gstreamer.freedesktop.org/features/index.html)

# Architecture Overview

GStreamer is a library written in C and utilizes GObject and GLib extensively. It provides language bindings in multiple languages, including Python and C++. It has support for multiple platforms including Windows, Linux, Android, iOS and OSX.

# Design overview
GStreamer handles the processing of media with the concept of a media pipeline. A pipeline is made up of a series of elements that handle the creation, processing and presentation of different kinds of media data. Media can be of any form, be it audio, video, text or any other type of data. Because elements know what kind of data they can accept as input and what data they produce, communication between elements can be negotiated even dynamically during runtime, allowing for complex and dynamic pipelines. 

As previously stated, a pipeline comprises of a series of elements. There are 3 types of elements:
* Sources: They produce media data. For example, this can be generated, read from disk, from the network or from a device.
* Filters elements. These take data and perform certain operations on the data. These can take multiple forms and can have one or more import and one or more outputs. 
* Sinks: These are data endpoints for a media pipeline. This can be for instance, a device, like a screen of a speaker or it can be output into a network.

Elements use Pads to communicate data to one another. Pads connect to one another and handle the data transfer between elements as well as the resolution of what format the data being transfered will have. An example of a simple pipeline is the following:

![GStreamer pipe demo](img/GStreamer/gstdemopipe1.png)


# Installation

Installing GStreamer on Linux can be done using the package manager, in our case apt. All you need to do is:

```Bash
apt-get update
apt-get install gstreamer1.0
```