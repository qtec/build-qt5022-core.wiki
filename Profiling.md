# Profiling

Qtec cameras provides a good set of tools for profiling your imaging applications and get the most of your hardware. 


## gst-top-1.0

gst-top is part of gst-instruments. It provides a simple overview of a [[Gstreamer]] Pipeline, showing the percentage of CPU and time used. To use it just run add gst-top-1.0 before the Gstreamer app that you want to profile:

```
root@qt5022-fglrx:~# gst-top-1.0 gst-launch-1.0 videotestsrc num-buffers=100 ! autovideosink
Setting pipeline to PAUSED ...
Pipeline is PREROLLING ...
Pipeline is PREROLLED ...
Setting pipeline to PLAYING ...
New clock: GstSystemClock
Got EOS from element "pipeline0".
Execution ended after 0:00:03.333727784
Setting pipeline to PAUSED ...
Setting pipeline to READY ...
Setting pipeline to NULL ...
Freeing pipeline ...
ELEMENT                              %CPU   %TIME   TIME
autovideosink0                        18.5   87.5   65.8 ms
videotestsrc0                          2.7   12.5   9.42 ms
autovideosink0-actual-sink-xvimage     0.0    0.0      0 ns
pipeline0                              0.0    0.0      0 ns

```

You can find more information about gst-top-1.0  at its [official page](https://github.com/kirushyk/gst-instruments)

