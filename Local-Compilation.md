# Local compilation

Qtechnology cameras can be used as a standalone development platforms. This means that you can not only execute code on the cameras, but also compile it inside.

## Setup

On the standard installation, [GCC](https://gcc.gnu.org/), make and gdb comes pre-installed. If you have remove the packages or you are using a minimum installation you can install it with apt-get:

```
apt-get install binutils libgcc-dev gcc-symlinks g++-symlinks libc6-dev eglibc-staticdev make gdb
``` 

## Hello World!

We will describe how to make an application with no system dependencies (libraries)

* Use your favourite editor to create a C application and its Makefile:

hello.c:
```C
#include <stdio.h>

int main(int argc, char *argv[]){

	fprintf(stdout, "Hello Camera!\n");

	return 0;
}
```

Makefile:
```make
TARGETS = hello

all: ${TARGETS}

clean:
	${RM} ${TARGETS} core *.o

```

Now just run make and then execute your program

```
root@qt5022-fglrx:~# make
cc     hello.c   -o hello
root@qt5022-fglrx:~# ./hello 
Hello Camera!
```

## Using other libraries

Before you can use a librar