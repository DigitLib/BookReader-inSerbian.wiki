### Define a dimensions of image - check in file properties.
NOTE: Recommended that all images have the same dimensions (eg. 1200x860). <br>
Add new dimension parameters in lines 11 and 16

![Dimensions](https://github.com/DigitLib/wiki-images/blob/master/first.jpg)

### Link it to your images
Add link to images of the object in line 28<br>
NOTE: check the extension of the file, if it is **.JPG** then modify **'.jpg'** at he end of a line to **'.JPG'**<br>
You can use this model **var url = '../../filename_'+leafStr.replace(re, imgStr)+ '.jpg';** to call directly from dir and not from http(s). This is good solution if you work in local and then update it all on a server, besides you dont need to search for an address of that file<br>(eg. https://server.name/dir1/dir2/filename_01.jpg).<br>It will work whereever you put it.

![Link-to=images](https://github.com/DigitLib/wiki-images/blob/master/second.jpg)

### Define number of pages, Title an link to website page of the object
Define number of image files you have in line 80<br>
Add Title and past a link to web page of the digital object is.

![Description-and-pages](https://github.com/DigitLib/wiki-images/blob/master/third.jpg)

**THAT'S IT!**