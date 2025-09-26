# OpenGL Base project

## Requirements

### Windows
You will need some version of the Visual Studio Build Tools.

For the editor I personally recomend using Visual Studio Code with the CMake extension for building and running the project, 
but you can also use other IDE like CLion, Sublime etc.

**Disclaimer:** Raider is not supported for cmake projects.

### Linux
You will only need to install cmake from the package manager of your preference.

For the editor you can use everything that supports cmake projects but I highly recommend run it from terminal.


## Useful Commands:
To create the cmake files:

``cmake -S . -B "build" -DCMAKE_EXPORT_COMPILE_COMMANDS=1``

To build:

``cmake --build "build"``

To run:

Excecute the file inside your build folder.