This page covers the installation, from cloning to running, of libvmcu. If you don't know how to install libvmcu or if you face an issue while trying, this page might be for you.

# Requirements

* gcc
* make
* Linux/UNIX - based OS

### GCC
gcc is the compiler used to compile libvmcu. Personally I am using gcc version 7.5.0 when compiling.

### Make
make is the build automation tool for this project.

### Linux/UNIX - based OS
Currently libvmcu is Linux-only. So a Linux/UNIX - based OS is essential.

# Installation

Once all requirements are met, we can start to setup the project.

**Step 1**: Clone this repo
```console
You@Terminal:~$ git clone https://www.github.com/Milo-D/libvmcu-Virtual-MCU-Library.git/
```

**Step 2**: Run 'make' to compile
```console
You@Terminal:~$ make clean all
```
Now we should have compiled an archive. libvmcu.a can be found in build/apps/

**Step 3**: Create a small driver 
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#include "libvmcu_analyzer.h"
#include "libvmcu_system.h"

int main(void) {

    vmcu_report_t *report;

    if((report = vmcu_analyze_ihex("f.hex")) == NULL)
        return -1;

    vmcu_report_dtor(report);
    return 0;
}
```
The required headers libvmcu_analyzer.h and libvmcu_system.h
can be found in engine/include/libvmcu/
 
**Step 4**: Compile driver
```console
You@Terminal:~$ gcc -Iengine/include/libvmcu/ -c driver.c -o driver.o
```

**Step 5**: Link with lvmcu and lm
```console
You@Terminal:~$ gcc -o driver driver.o -L/build/apps/ -lvmcu -lm
```

That's it.

# Installation - Troubleshooting

- Do not forget to link math library (-lm)


