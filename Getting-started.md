This page covers the installation, from cloning to running, of MDX. If you don't know how to install MDX or if you face an issue while trying, this page might be for you.

# Requirements

* gcc
* make
* ncurses
* Linux/UNIX - based OS

### GCC
gcc is the compiler used to compile MDX. Personally I use gcc version 7.5.0 when compiling MDX.

### Make
make is the build automation tool for this project.

### NCurses
NCurses is the only library needed. It provides MDX with a more modern CLI.

### Linux/UNIX - based OS
Currently MDX is Linux-only. So a Linux/UNIX - based OS is essential.

# Installation

Once all requirements are met, we can start installing MDX.

**Step 1**: Clone this repo.
```console
You@Terminal:~$ git clone https://www.github.com/Milo-D/MDX-Assembly-Debugger.git/
```

**Step 2**: Run 'make' to compile MDX.
```console
You@Terminal:~$ make clean all
```

**Step 3**: (Optional) Move mdx to /usr/bin/
```console
You@Terminal:~$ mv build/apps/mdx /usr/bin/
```

**Step 4**: Run MDX.
```console
You@Terminal:~$ mdx <file.hex>
```

# Installation - Troubleshooting

Possible pitfall might be:

- incompatible version of gcc. Try using version 7.5.0. It is the version I use when developing MDX.
- otherwise check wether the installation of NCurses succeded.


