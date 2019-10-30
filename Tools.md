## Random Image Generator

Finding 100000 images to do the testing with was a bit of a problem. I ended up writing a Python script to generate them for me.  
You can generate as many as you want by providing the number of directories to create, and the number of files per directory as parameters.  
The images themselves are just random shapes & colours & formats (png & jpg ).

**usage:** `python createimages.py <number of directories> <number of files>`  
**Source** https://github.com/russellnbrown/imgcollection/tree/master/tools

## Database Viewer

This is a really simple C# WPF application to display the first 150 images in a database. It only displays the thumbnails in the images.bin file as the other files are simple text files. It is useful as a check that the image part of the database is created OK.

**usage:** `cs_view  <database location>`  
**Source** https://github.com/russellnbrown/imgcollection/tree/master/cs_viewer

