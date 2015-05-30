# The Median Image plugin takes in a stack and produces a median image

# Details

The Median Image is produced by taking the median of each pixel value in the image stack.  So in the resulting median image, each pixel is the median of that pixel location through every frame of the image stack.

**This plugin can take awhile to run, depending on how many frames are in your stack.  While the median is being calculated, you can monitor the progress in the ImageJ status bar:**

![](http://um-qc.googlecode.com/files/MedianPlugin1.png)