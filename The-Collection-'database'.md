**Concept**

The image collection 'database' is actually just a collection of 3 files. It has been designed to be interchangeable between languages ( c, c++, C#, Java or Python  ) so that a collection can be created by one language and be used by another

**Structure**

The three files contain information about directories, files and images in files named dirs.tst, files.txt & images.bin



**Directories**

Named dirs.txt, it contains a root directory in the first line. Subsequent lines are a csv of 2 columns:
Column1 - The relative ( to root ) path of the directory 
Column2 - A csc32 hash of that path.

*eg.*




