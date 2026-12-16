# iLLD Release TC3x

[API documentation](https://infineon.github.io/illd_release_tc3x/)

## Folder structure
illd_release_tc3x contains the following folders and file
* `github`   : Contains the github workflow files.
* `doc`      : Contains the doxygen files, README containing link to github IO documentation and iLLD Release notes.
* `examples` : Contains the BaseFramework for all the TC3xx devices and BlinkyLed example project
* `scripts`  : Contains the scripts for generating doxygen documentation.
* `src`      : Contains the source code for TC3xx.
* `IfxLicense`: Contains the click license for TC3xx.
* `Readme.md`: Contains information about the folder structure, package usage and iLLD software
			   release version.


## Build Instructions & Usage
The TC3xx BaseFramework project contains only the AppSw, Libraries need to be added for compilation.
Create Libraries folder under "BaseFramework_TC39B\0_Src" and copy the content from illd_release_tc3x\src\BaseSw into it.

## Build BlinkyLed Example
For instructions on integrating the example files into the TC3xx Baseframework, please refer to the Example_BlinkingLED.pdf document.

To compile the iLLDs for the TC39xB device, add the following macros to the AppSw/CpuGeneric/Config/Ifx_Cfg.h file:
	
	#define DEVICE_TC39XB			1
	#define IFX_PIN_PACKAGE_516		1 /**< Pin package supported: IFX_PIN_PACKAGE_516, IFX_PIN_PACKAGE_LFBGA292,
									   * IFX_PIN_PACKAGE_LFBGA292_ADAS, IFX_PIN_PACKAGE_LFBGA516 
									  */

When building the blinky example for other devices, update the Ifx_cfg.h file accordingly by adding the relevant device-specific macros.								  
									  
## iLLD version info
iLLD Release version	V1.23.0

								   
## Revision History
For a summary of changes, please refer to Section 3.1 of the release notes in the doc folder.


## API Documentaion
The iLLD API reference is published as GitHub Pages: https://infineon.github.io/illd_release_tc3x/