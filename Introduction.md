
**What is it ?**

ImgCollection is a database created from a collection of images. It allows searching of the database to find matching images. Matching images are sorted in order of closeness with exact matches first and then similar images. 

**Why ?**

A number of years ago I wrote a c++ application to create the database and perform the searches. When I got into Java programming I decided to do the same thing in Java just to compare speeds etc. 

This gradually grew to include C, C# & Python and some test tools & some image viewers, oh, and then some assembler just because. I'll go into those later.

**The initial C++ vs. Java vs. Python results**

These speeds show the times to load & search the database. The image collection used is 100,000 images spread over 100 directories, occupying approx 2.15GB disk space. 

![Speed Tests](https://github.com/russellnbrown/imgcollection/blob/master/testing/speeds1.PNG)

As you  might expect c++ comes out on top, but it was a little unexpected to find Python doing better than Java.

These speeds show the times to create & save the database, but these timings aren't particularly useful as they obviously rely heavily on the library used to process the image files. In this case I used <a href="http://freeimage.sourceforge.net/">freeimage</a> for C++, javax.imageio for Java & Pillow for Python. 

![Speed Tests](https://github.com/russellnbrown/imgcollection/blob/master/testing/create1.PNG)

