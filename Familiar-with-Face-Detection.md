Before we start to write the code first we need to understand how it is work. So that our concept is clear.

# How Do Computers “See” Images?

The smallest element of an image is called a pixel, or a picture element. It is basically a dot in the picture. An image contains multiple pixels arranged in rows and columns.
You will often see the number of rows and columns expressed as the image resolution. For example, an Ultra HD TV has the resolution of 3840x2160, meaning it is 3840 pixels wide and 2160 pixels high.
But a computer does not understand pixels as dots of colour. It only understands numbers. To convert colours to numbers, the computer uses various colour models.
In colour images, pixels are often represented in the RGB colour model. RGB stands for Red Green Blue. Each pixel is a mix of those three colours. RGB is great at modelling all the colours humans perceive by combining various amounts of red, green, and blue.
Since a computer only understands numbers, every pixel is represented by three numbers, corresponding to the amounts of red, green, and blue present in that pixel. 
In grayscale (black and white) images, each pixel is a single number, representing the amount of light, or intensity, it carries. In many applications, the range of intensities is from 0 (black) to 255 (white). Everything between 0 and 255 is various shades of grey.
If each grayscale pixel is a number, an image is nothing more than a matrix (or table) of numbers:
<p align="center">
<img src="https://github.com/kmhmubin/Human-Face-Recognition-Attendance-System/blob/master/Document%20Metarial/Doc%20Images/How%20face%20detection%20work.png">
<br>Fig: pixel matrix
</p>
 
In colour images, there are three such matrices representing the red, green, and blue channels.

# What Is Face Detection?
**Face detection** is a type of computer vision technology that is able to identify people’s faces within digital images. This is very easy for humans, but computers need precise instructions. The images might contain many objects that aren’t human faces, like buildings, cars, animals, and so on.
It is distinct from other computer vision technologies that involve human faces, like facial recognition, analysis, and tracking.
Facial recognition involves identifying the face in the image as belonging to person X and not person Y. It is often used for biometric purposes, like unlocking your smartphone.
Facial analysis tries to understand something about people from their facial features, like determining their age, gender, or the emotion they are displaying.
Facial tracking is mostly present in video analysis and tries to follow a face and its features (eyes, nose, and lips) from frame to frame. The most popular applications are various filters available in mobile apps like Snapchat.

# How does Face Detection work?
Firstly the image is imported by providing the location of the image. Then the picture is transformed from RGB to Grayscale because it is easy to detect faces in the grayscale. After that, the image manipulation used, in which the resizing, cropping, blurring and sharpening of the images done if needed. The next step is image segmentation, which is used for contour detection or segments the multiple objects in a single image so that the classifier can quickly detect the objects and faces in the picture.
The next step is to use the algorithm. The algorithm used for finding the location of the human faces in a frame or image. All human faces shares some universal properties of the human face like the eyes region is darker than its neighbour pixels and nose region is brighter than the eye region.



