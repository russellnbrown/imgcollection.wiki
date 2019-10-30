## C++

This is available as a windows Visual Studio 2019 project or as a linux Makefile. It is dependant on the FreeImage library available [here](http://freeimage.sourceforge.net/). 

Source is available [here](https://github.com/russellnbrown/imgcollection/tree/master/cpp_build_scan)

I have used the ISO C++17 language standard as it includes the filesystem directory iteration methods, eg.  _std::filesystem::recursive_directory_iterator_. This allows the software to be compiled on windows & linux without any significant #ifdef WIN32 directives.

### Windows

The solution uses an environment variable %IMGTHIRDPARTY% to  locate the freeimage library which you will need to setup.
The solution will build Debug32, Relase32 & Release64 versions.

### Linux

The FreeImage & FreeImagePlus libraries will need to be downloaded from the free image site. It is a reasonably simple make; make install operation.
You will also need to make sure you have g++-9 available ( to provide c++17 functionality ). This will almost certainly require you to update your g++ environment. I didn't have any problems doing this, but needless to say you run the risk of ruining your existing development environment if you do this. You have been warned!  

Use apt-get install g++-9 to install it. You will also need to use g++-9 -std=c++17 to compile ( see Makefile )

### Running

To create : `cimage -c <database location> <collection location>`  

To search: `cimage -s <database location> <file to find>`

## C

The C version can be built under windows or linux. For windows, open the .sln file with Visual Studio 19 or later. For linux, used the included Makefile.

Source is [here](https://github.com/russellnbrown/imgcollection/tree/master/c_build_scan)

### Running

To create : `c_build_search.exe -c <database location/> <collection location>`  

To search: `c_build_search.exe -s <database location/> <file to find>`

## C#

The C# version can only be built for windows. Open the .sln file with Visual Studio 19 or later. 

Source is [here](https://github.com/russellnbrown/imgcollection/tree/master/cs_build_scan)

### Running

To create : `cs_build_search.exe -c <database location/> <collection location>`  

To search: `cs_build_search.exe -s <database location/> <file to find>`

## Python

This is built with Visual Studio 2019 using the Python plugin. Source is [here](https://github.com/russellnbrown/imgcollection/tree/master/py_build_scan) The Python environment is 3.6(64bit). You will need to install the Pillow module which is a _replacement _for PIL. It can't be used in conjunction with PIL. 

There is a Visual Studio solution available, but this isn't a requirement, although it is useful for debugging.

To create: `python  pimage.py -c <database location> <collection location>`  
To search: `python  pimage.py -s <database location> <file to find>`

## Java

This is built with Netbeans 10. It uses JavaFX 12. This is no-longer included in Netbeans and has to be downloaded and included separately. Instructions are [here](https://openjfx.io/openjfx-docs/#IDE-NetBeans)
Source is [here](https://github.com/russellnbrown/imgcollection/tree/master/java_build_scan) and includes the Netbeans project files.

There are a couple of other thirdparty libraries which are included in the thirdparty directory. The resultant jar & libraries are put under the 'dist' directory. This works under windows and linux.

### Running

To create: `java -jar jimage.jar -c <database location> <collection location>`  
To search: `java -jar jimage.jar -s <database location> <file to find>`

