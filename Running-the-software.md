**Command line parameters**

All versions use the same set of parameters:

To create the collection

<pre>-c [collection name] [root directory]</pre>

Where <collection name> is the name of the collection to be created and is used to create a directory containing the three collection files and <root directory> is the top level directory containing the images to be scanned.

To search the collection

<pre>-s [collection name] [file to be searched for]</pre>

All paths can be absolute or relative to current location.

Where [collection name] is as above, and [file to be searched for> is the path of an image files which is used to search the collection.

**Output**

Creating the collection will simply output the time taken to create the collection. The searching will result in a list of files matching the image searched for and a 'closeness' value. The list is in order of 'closeness' with exact matches having a closeness of '0' and the others increasing from 0.

The closeness is explained [here](https://github.com/russellnbrown/imgcollection/wiki/Closeness-value)

**Examples**
<pre>
C++    : **cpp_build_search.exe -c set1.db /Path/To/Images**<br>
C      : **c_build_search.exe -c set1.db /Path/To/Images**<br>
Python : **python py_build_search.py -c set1.db /Path/To/Images**<br>
Java   : **java -jar java_build_search.jar -c set1.db /Path/To/Images**<br>
</pre>

