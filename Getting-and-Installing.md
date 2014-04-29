Kassiopeia is currently only available as source code that must be compiled on your system.

## Requirements
* OS: Linux or MAC
* Compiler:
  * Clang (recommended) 3.1 or better
  * gcc (?)
* [CMake](http://www.cmake.org) version 2.6 or better; the ccmake or cmake-gui interface is highly recommended
* [GSL](http://www.gnu.org/software/gsl)
* [ROOT](http://root.cern.ch) (optional, but highly recommended?)
* [VTK](http://www.vtk.org) (optional, but recommended)
* [Boost](http://www.boost.org) (optional)

## Downloading the source
* [Download](https://github.com/KATRIN-Experiment/Kassiopeia/releases) a copy the most recent release (or previous versions) in .tar.gz or .zip format.
* Clone the [repository](https://github.com/KATRIN-Experiment/Kassiopeia).

## Installing Kassiopeia
### Configuring the Installation
Kassiopeia is configured for your system using the CMake build system. We highly recommend that you use the ccmake or cmake-gui interface for configuring Kassiopeia.

### Compiling and Installing
The following two commands will, respectively, compile and install Kassiopeia:
```
   > make
   > make install
```
If everything goes well, Kassiopeia is ready to use.  If you ran into problems, please see the [[Installation Problems|Getting and Installing#Installation Problems]] section below for help.

## Installation Problems
### Known Issues

### New Problems!
Please submit an [issue](https://github.com/KATRIN-Experiment/Kassiopeia/issues) describing your problem.