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

## perf

Perf is a Linux profiler that uses performance counters. There is an extensive tutorial for perf on its [wiki](https://perf.wiki.kernel.org/index.php/Tutorial), here we will just go through its basic use for system wide profiling.

#### perf-top

This command generates and displays a performance counter profile in real time. To use it, just run as root

```
root@qt5022-fglrx:~# perf top
```

That will generate a real time view like this: ![perf](img/perf.png)

The first column represents the cpu% used, the second column the library/application name and the third the symbol (function name) where the cpu time is spent.

If perf does not have the symbol information of a library it will shot its address.

You can install the symbol information of a library installing its -dbg package. Eg. For libc:

```
root@qt5022-fglrx:~# sudo apt-get install libc6-dbg
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following NEW packages will be installed:
  libc6-dbg
0 upgraded, 1 newly installed, 0 to remove and 0 not upgraded.
Need to get 6703 kB of archives.
After this operation, 0 B of additional disk space will be used.
Get:1 http://release.qtec.com:5022/core/cesium/qt5022-fglrx/deb/bobcat_64/ ./ libc6-dbg 2.23-r0.17 [6703 kB]
Fetched 6703 kB in 1s (6591 kB/s)
Selecting previously unselected package libc6-dbg.
(Reading database ... 27852 files and directories currently installed.)
Preparing to unpack .../libc6-dbg_2.23-r0.17_amd64.deb ...
Unpacking libc6-dbg (2.23-r0.17) ...
Setting up libc6-dbg (2.23-r0.17) ...
```

After installing that package we get the following output, Where all the symbols of libc are resolved (no more 0x...)
![perf2](img/perf2.png)

We can even get a more detailed view if we use the arrow keys to move to one of the items and press enter and select the option Annotate. That will show you the specific assembly instruction where the time is consumed.
![perf3](img/perf3.png)

## LTTNG

Qtec cameras also support Linux Trace Toolkit Next Generation. Its usage goes beyond the scope of your document. You can install LTTNG on your camera with the following command:

```
root@qt5022-fglrx:~# apt-get install lttng-modules lttng-tools
```

The [official documentation](http://lttng.org/docs/) goes through all its capabilites
