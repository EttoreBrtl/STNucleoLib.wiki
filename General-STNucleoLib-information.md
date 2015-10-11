# General STNucleoLib information
This page gives some general information about the STNucleoLib project

## Goals and future growth
The goal of this project is to create a library, or software layer, that simplifies the usage and application programming of the STNucleo boards. Since many developers are already familiar with the Arduino API (and since the STNucleo boards have an Arduino-compatible connector), STNucleoLib implements an API that is very similar to the Arduino API, with the difference that is developed in plain C instead of C++.

STNucleoLib currently supports only the STNucleoF411RE board (which is the board I have and can test my code on). I'm planning to add support for other boards in the future.

STNucleoLib currently depends on CMSIS and STM32F4xx HAL libraries (included in the repository). My plan is to implement some minimal drivers included in the STNucleoLib code and add a configuration that allows to decide whether to use the HAL drivers or the STNucleoLib drivers (so that the HAL driver dependency is dropped, apart from the minimal set of include files that describe the memory and peripheral register map).

## Folder structure
The STNucleoLib folder structure is the following:
* STNucleoLib - contains all the source files of the STNucleoLib project. The intent is to have all the main code needed by the library in this directory, apart from the external dependencies like the STM32 HAL drivers and the CMSIS.
* STM32_drivers - contains the CMSIS and STM32 HAL drivers from STMicroelectronics
* Examples - contains some sample projects (for Eclipse) that can be used as a starting point to develop your own application and to test the STNucleoLib functionality
* doxygen - contains a Doxyfile that can be used to generate the STNucleoLib HTML documentation 

## Documentation
The documentation is embedded in the source files by means of doxygen comments. A Doxyfile is provided in the doxygen folder. You can simple run doxygen from the doxygen folder to generate the html documentation of the project. To open the generated documentation, open the generated doxygen/html/index.html file.

## Running the examples
STNucleoLib release includes Eclipse projects that can allow to see STNucleoLib in action and can be used as a starting point for new applications.

To run an example with Eclipse, run Eclipse CDT and select the Examples folder as workspace. Click on File -> 
Import. In the window that pops up, select General -> Existing project into workspace.Select "Select root directory", click Browse and select the example project you want to run. The project should appear in the Projects section. Select it and click Finish.

If everything went fine, you should have the project correctly imported in your workspace and visible in your project explorer. If your toolchain is setup correctly, you should be able to build the project and get the executable (.elf).

Once you built the project, you can run it by double clicking on the project name in the project explorer, selecting Debug as -> Debug configurations, expand GDB OpenOCD Debugging, selecting the debug configuration for your build target and pressing Debug on the bottom right of the window.