# Remote Compilation

Instead of building your applications in the camera, you might want to build them on your development machine. This is supported on Qtechnology cameras via a Software Development Kit. You can read the full documentation at Yocto [official page](http://www.yoctoproject.org/docs/2.1.2/sdk-manual/sdk-manual.html).

On the next lines we will show you how a simple hello world can be build using the Standard SDK.

* You need to download the [SDK image](http://release.qtec.com:5022/core/cesium/qt5022-fglrx/sdk/poky-qtec-glibc-x86_64-qtec-core-dev-image-bobcat_64-toolchain-2.1.1.sh) in your computer.

* Then you will launch the SDK installer

```
chmod a+x poky-qtec-glibc-x86_64-qtec-core-dev-image-bobcat_64-toolchain-2.1.1.sh 
./poky-qtec-glibc-x86_64-qtec-core-dev-image-bobcat_64-toolchain-2.1.1.sh
```

>  It will ask you for an installation folder. By default is _/opt/poky-qtec/2.1.1_ . If you want to install the SDK there make sure that the folder _/opt/poky-qtec/_ exists and is user writteable


