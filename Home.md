# Image Database

**What is it ?**

It's an application which allows you to create an Image Database from a collection of images. Once created, you can then search that database with an image file and find matching images. These matches are ordered with a 'closeness' value which ranges from an exact match, through the same image in different resolutions & file types, same image with or without watermarking/text overlays and finally similar looking images. 

It can be integrated into other applications, such as an image browser, to provide fast thumbnails & search capabilities. 

**What is it written in**

There are 5 versions available, C++ ,C ,C# ,Python and Java

**Why ?**

Some time ago I wrote the image search as a C++ program. When I started programming in Java I rewrote it just to see how it compared speed wise to the C++ version. Then I got a bit carried away and rewrote it again in Python, C# & C.

**The 'Database'**

The database is actually just a collection of 3 files. It's format is described [here](https://github.com/russellnbrown/imgcollection/wiki/The-Collection-'database') and is the same for each software platform, so a collection can be created by Python and searched by Java etc etc.

There is a c++ library version [here](https://github.com/russellnbrown/imgcollection/tree/master/cpp_library) which uses MySQL as the database. However, this is much slower ( 10 times ) in saving / loading data from a real database. 
 
**How do the different versions compare speed-wise**

In a nutshell, C > C++ > C# > Python > Java

These speeds show the times to load & search the database. The image collection used is 100,000 images spread over 100 directories, occupying approx 2.15GB disk space. 

![Speed Tests](https://github.com/russellnbrown/imgcollection/blob/master/testing/speeds1.PNG)

These speeds show the times to create & save the database, but these timings aren't particularly useful as they obviously rely heavily on the library used to process the image files. In this case I used <a href="http://freeimage.sourceforge.net/">freeimage</a> for C++, javax.imageio for Java & Pillow for Python. 

![Build Tests](https://github.com/russellnbrown/imgcollection/blob/master/testing/create1.PNG)


