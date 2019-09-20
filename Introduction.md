
**What is it ?**

ImgCollection is an image collection database created from a set of images. It allows searching of the collection to find matching images. Matching images are sorted in order of closeness with exact matches first and then similar images. 

It can be integrated into other applications, such as an image browser, to provide fast thumbnails & search capabilities. 

**Why ?**

A number of years ago I wrote a c++ application to create the database and perform the searches. When I got into Java programming I decided to do the same thing in Java just to compare speeds etc and also provide a jfx image viewer with image searching built in. 

This gradually grew to include C, C# & Python and some test tools & some more image viewers, oh, and then some assembler just because. I'll go into those later.

**The 'Database'**

The database is actually just a collection of 3 files. It's format is described [here](https://github.com/russellnbrown/imgcollection/wiki/The-Collection-'database') and is the save for each software platform, so a collection can be created by Python and searched by Java etc etc.

**The initial C++ vs. Java vs. Python results**

These speeds show the times to load & search the database. The image collection used is 100,000 images spread over 100 directories, occupying approx 2.15GB disk space. 

![Speed Tests](https://github.com/russellnbrown/imgcollection/blob/master/testing/speeds1.PNG)

As you  might expect c++ comes out on top, but it was a little unexpected to find Python doing better than Java.

These speeds show the times to create & save the database, but these timings aren't particularly useful as they obviously rely heavily on the library used to process the image files. In this case I used <a href="http://freeimage.sourceforge.net/">freeimage</a> for C++, javax.imageio for Java & Pillow for Python. 

![Build Tests](https://github.com/russellnbrown/imgcollection/blob/master/testing/create1.PNG)

