**Concept**

The image collection 'database' is actually just a collection of 3 files. It has been designed to be interchangeable between languages ( c, c++, C#, Java or Python  ) so that a collection can be created by one language and be used by another

**Structure**

The three files contain information about directories, files and images in files named dirs.tst, files.txt & images.bin

![Files](https://github.com/russellnbrown/imgcollection/blob/master/testing/dbfiles.PNG)

**Directories**

Named dirs.txt, it contains a root directory in the first line. Subsequent lines are a csv of 2 columns:

1. The relative ( to root ) path of the directory.
2. A csc32 hash of that path.

*eg.*

C:/TestEnvironments/img/testfiles
2043925204,/
35334824,/1
752152529,/10
86239628,/100
1540611911,/11

**Files**

Named files.txt, it contains three columns describing the image files:

1. The crc32 directory hash of the directory the file is in ( links to dirs.txt crc32 hash )
2. The crc32 hash of the image associated with the file ( links to the images.bin crc32 hash )
3. The file name

*eg*

35334824,1948141678,file_1000.jpg
35334824,1959788281,file_100.jpg
35334824,262671389,file_10.png
35334824,130030753,file_1.png

**Images**

Named images.bin. This is binary file it contains multiple 2 value records, the record format is:

1. 8 bytes - A 'long' containing the crc32 hash of the image
2. 786 bytes - The image thumbnail ( 16 * 16 * 3 bytes ) 

