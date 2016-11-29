# Introduction

Qtechnology provides an easy interface for working with the cameras.

The camera interface is a web based solution built using GWT. It is accessible through the port 80 (default web port) at the camera IP address. The camera runs a web server and any client on the same network can connect to it using a web browser.

The camera interface allows the user to:
- View a live stream from the camera
- Download JPEG, PPM and RAW images from the camera
- Access to all [Video4Linux](../Video4Linux) controls
- Easy setup of different settings like: framerate, exposure time, image size (and cropping area), adjust white balance, etc

It also has some utilities for analyzing the images: histogram, color mapping, sharpness (focus) measurements, etc.

Moreover, it also allows for some simple image manipulations like contrast enhancement and image subtraction.

# Accessing the camera interface

Open a browser and type the camera IP address on the address bar.

The Qtec cameras have a default setup which expects a DHCP address at ETH port A and have a fixed IP address (10.100.10.100) at ETH port B.

The following page will load:
![GWT Camera Interface](img/Camera%20settings.png)

## Interface Overview

The camera interface is divided into tabs which group certain functions together.

![Interface Overview](img/Interface%20overview.png)
Camera Interface Overview: highlighting the different areas of the interface

### Header area

The name of the current tab is displayed in the middle of the header area. The available tabs are displayed in the menu bar below the header area, and the sub-tabs of the selected tab are displayed below the menu bar (in the sub-menu bar).

General information about the camera is displayed on the right side of the header area:
- Camera name
- Sensor Type: for example in the picture above 4Mpx CMOS with Bayer filter
- MAC address
- IP address

Lastly, on the right side of the menu bar there is a box for the selection of the video device to be used (relevant for cameras with multiple image sensors).

### Tabs

Most of the tabs available have a similar layout:
- An image viewer area to the left: showing a live stream from the camera
- And a control panel to the right: where different camera settings can be adjusted (the available controls depend on the chosen tab)

### Image Viewer Area

Shows a live feed from the camera and has some built in functionality:

- Zoom control bar: allows the user to zoom in and out in the image as well as 2 buttons for quickly adjusting the zoom level to either 100% or a view fit (scales the image so that it completely fills the allocated area)

- Frame number counter: shows the current frame number

- Color mapping bar: allows the user to enable color mapping of the image. It substitutes the existing colors with an “artificial” color encoding based on the pixel intensity (grayscale values). Areas with higher intensity will be reddish and lower intensities will be blueish (with orange, yellow, green and cyan in between). It can be used to highlight certain features in the images. It is possible to adjust the limit values (the minimum which will be blue and the maximum which will be red) manually or automatically (based on the image limits).

![Color Mapping example](img/color%20map.png)
Color Mapping example: Red and Blue values automatically adjusted based on the minimum and maximum pixel intensities of the image by using the "Get Range" button

- Download button: allows saving a PPM file (uncompressed image format) of the image
 - Converted to either RGB 24 bit (P6) or Grayscale (P5) in 8 bit or 16 bits

- Channel mapping bar: allows the user to change the mapping of the different image channels (red, green and blue). Different channels can be for example isolated, if desired.

![Channel Mapping: isolating blue channel](img/channel%20mapping%20blue.png)
Channel Mapping example: isolating the blue channel

- Image manipulation bar: allows for some simple image manipulations
 - Image subtraction: allows subtracting a reference image from the current camera image
 - Image division: allows dividing the current camera image by a reference image
 - Contrast Stretching: allows doing contrast enhancement by different methods:
    - Linear methods (image normalization)
        - Absolute: the minimum pixel intensity of the image will be shifted to zero and the maximum to 255 (values in between are linearly interpolated).
        - Histogram based methods: use a histogram in order to discard certain pixels in order to avoid outliers having too big of an influence
            - Extremes cutoff: similar to Absolute, except that it discards the 5% brightest and 5% darkest pixels
            - Histogram peak cutoff: similar to Absolute, except that it discards pixels below 5% of the histogram peak
    - Non-linear methods (image equalization)
        - CDF: uses in cumulative distribution function in order to equalize the image
        - SQRT: similar to CDF, except it uses the square root of the histogram values (gives a smoother equalization)

Contrast Stretch: Off      |  Contrast Stretch: Extremes Cutoff
:-------------------------:|:-------------------------:
<img src="img/contrast%20strech%20off.png" width="100%" alt=Contrast Stretch: Off> | <img src="img/contrast%20strech%20extremes.png" width="100%" alt=Contrast Stretch: Extremes Cutoff>
Contrast Stretch example: Without contrast stretching vs with "Extremes Cutoff" contrast stretching method

- Histogram button: opens a histogram window
 - Can be setup to update the histogram manually or automatically.
 - Can show the histogram of the different color channels
 - Choose between linear, log scale or cumulative distribution
 - Selectable number of bins (must be multiple of 2)
 - Information about peak value
 - The histogram box can be moved around freely

![Histogram](img/histogram.png)
Histogram example

# Camera Features

The Qtec cameras have a lot of special features which allow for advanced functionality.

## Pixel Formats

The cameras support a variety of pixel formats for outputting the images (different applications require/benefit from using different formats):
- Grayscale 8 or 16 bit (Big/Little Endian)
- If using a sensor with a Bayer filter
 - Decimated color formats (output images with half the sensor resolution by picking the color pixels directly from the bayer filter, no interpolation)
     - RGB and BGR 24 bit (8 bit per color)
     - RGBA and BGRA 32 bit (8 bit per color + alpha channel)
 - RAW Bayer formats (can then be interpolated in order to generate full resolution color images)
     - BGBG/GRGR
     - GBGB/RGRG
     - GRGR/BGBG
     - RGRG/GBGB
 - UYVY and YUYV 4:2:2
 - HSV color space formats: Hue, Saturation, Value (8 bit per channel) instead of RGB (very useful for image processing)

## Image Cropping

Smaller images allow for a higher output framerate (as well as reducing the load on image processing applications).

Therefore it is possible to select a smaller area of the sensor from which the images should be produced, this is referred to as cropping.
With Qtec cameras the user is able to select multiple cropping areas to compose the image: up to eight regions with the same width but varying height.

See the chapter on the [Image Size Tab](#image-size-tab) for more information.

### Line skipping

Moreover it is also possible to periodically skip a certain number of image lines: read one line and then skip 1, 2, 3, ... lines.

### Binning

# Tabs

## Camera Settings Tab

## Image Size Tab