**Command line parameters**

All versions use the same set of parameters:

To create the collection

-c <collection name> <root directory>

Where <collection name> is the name of the collection to be created and is used to create a directory containing the three collection files and <root directory> is the top level directory containing the images to be scanned.

To search the collection

-s <collection name> <file to be searched for>

All paths can be absolute or relative to current location.

Where <collection name> is as above, and <file to be searched for> is the path of an image files which is used to search the collection.

**Output**

Creating the collection will simply output the time taked to create the collection. The searching will result in a list of files matching the image searched for and a 'closeness' value. The list is in order of 'closeness' with exact matches having a closeness of '0' and the others increasing from 0.

The closeness is explained [here](https://github.com/russellnbrown/imgcollection/wiki/Closeness-value)

**Examples**

C++    : *cpp_build_search.exe -c set1.db /Path/To/Images*<br>
C      : *c_build_search.exe -c set1.db /Path/To/Images*<br>
Python : *python py_build_search.py -c set1.db /Path/To/Images*<br>

