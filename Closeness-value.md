**How it is calculated**

In the basic xx_build_search versions of the software, the closeness is calculated a a simple absolute delta of each of the RGB values for each pixel. This is very simple but can be improved upon. 

The C++ version has a number of additional approaches:-

* Luma- Each RGB value is given a different weight depending upon how the eye perceives colour, for instance, differences in blue are harder to see and blue is given a lower weight.<br>
* Mono- Each RGB value is converted to a grayscale value and the delta of that used instead.<br>
* Assembler - An implementation of the Simple algo done in assembler.<br>

but by default, the simple absolute method is used.

**Examples**

Using this small image set:-

![Samples](https://github.com/russellnbrown/imgcollection/blob/master/testing/samplefiles.PNG)

The search was run using image '2' as the file to be searched. The results were:-

![Results](https://github.com/russellnbrown/imgcollection/blob/master/testing/results.PNG)

Looking at the top five results:-

![Result Images](https://github.com/russellnbrown/imgcollection/blob/master/testing/resultimages.PNG)

The original & an exact copy have a closeness of '0'. The same image saved as a PNG rather than a JPG is next with a closeness of 4.2. With some text overlayed, it has a closeness of 40.6. The next closest is a similar image at 2713. The remaining files have much greater ( worse ) closeness values.


