# Build
## Cross Compiler
MatrixOS is build using a [GCC Cross Compiler](http://wiki.osdev.org/GCC_Cross-Compiler)
### GCC and Binutils
MatrixOS can be built with:

| Binutils:point_down: GCC :point_right: | 4.8.2 | 4.8.3 | 4.9.0 | 4.9.1 |
| -------------------------------------: | :---: | :---: | :---: | :---: |
| 2.24                                   | :+1:  |       | :-1:  |       |

[GNU Binutils Download](http://ftp.gnu.org/gnu/binutils/)
[GNU GCC Download](http://ftp.gnu.org/gnu/gcc/)

run this command
`sudo apt-get install libgmp3-dev libmpfr-dev libisl-dev libcloog-isl-dev libmpc-dev`

then follow this tutorial [GCC Cross-Compiler - OSDEV](http://wiki.osdev.org/GCC_Cross-Compiler)

# Make
To Compile the sources, run `make` in the source directory. This creates MatrixOS.iso in the root directory.
## Clean
use `make clean` in the src directory to remove object files. This is useful if you have edited header files or make stuffs up.