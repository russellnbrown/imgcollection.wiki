**C++**

This is built with Visual Studio 2019.  It is dependant on the FreeImage library available [here](http://freeimage.sourceforge.net/). 

Source is available [here](https://github.com/russellnbrown/imgcollection/tree/master/cpp_build_scan)
The included .sln file will build Debug32/Relase32/Release64 versions.

The FreeImage library was built separately and the thirdparty directory contains matching versions. If you wish to build it locally make sure you set the 'FREEIMAGE_LIB' compile definition to build a static version. You will also need to build the FreeImagePlus library.

**C** (a work in progress)

This is built with Visual Studio 2019. Uses the same FreeImage library used by C++. Source is [here](https://github.com/russellnbrown/imgcollection/tree/master/c_build_scan)

**Python**

This is built with Visual Studio 2019 using the Python plugin. Source is [here](https://github.com/russellnbrown/imgcollection/tree/master/py_build_scan) The Python environment is 3.6(64bit). You will need to install the Pillow module.

**Java**

This is built with Netbeans 10. It uses JavaFX 12. This is no-longer included in Netbeans and has to be downloaded and included separately. Instructions are [here](https://openjfx.io/openjfx-docs/#IDE-NetBeans)
Source is [here](https://github.com/russellnbrown/imgcollection/tree/master/java_build_scan) and includes the Netbeans project files.

