 ### INTRODUCTION

Due to the increase in demand of the manufacturing and marketing,it is required to fulfill the needs of fast manufacturing which is very difficult only by human workers alone.So the automated machines help us in these cases.With this need,we have come up with the sorting machine which sorts the materials or things based on colour and shape.This machine makes human work much more easier and faster.By this we can ensure errorless work.

### EXISTING SOLUTIONS TO THE PROBLEMS

1.Sorting materials by shape.


 


This machine separates the materials based on shape.[1]



2.Sorting materials based on colour.[1]

![](https://cdn.instructables.com/FRH/N22D/IX0PVUT1/FRHN22DIX0PVUT1.RECTANGLE1.jpg)

(a)candy sorting machine


This machine separates the materials based on colour.

### DIY PROJECTS

* Sorting gems[2]

This machine sorts based on colour.

Here it sorts the gems based on different colours.


* Sorting the materials by shape.[3]

**INFORMATION  WHAT WE FOUND**

* http://www.anthonyvh.com/2015/03/16/mm_sorting_machine/

There are two main methods of determining the color of each object. The first is using a color sensor. These sensors work by successively sampling the intensity of reflected light through 3 different color sensors. One drawback is that sampling does not happen at 1 point in time. Thus, if the object is moving, that might be problematic. More importantly though, is that many people seem to have trouble getting consistent results from these sensors, in particular to determine between e.g. red and orange. Because they are so cheap,
The way they have used  to detect colors is by using a camera.The main drawback here is that the electronic interface is much more complex. We can attest to this after having tried to interface with at least 4 different types and only managing to get semi-usable images from one of them. The fact that these camera modules often have over 150 32-bit configuration registers does not help matters.

* https://www.youtube.com/watch?v=F_4-iwNcRfU&t=36s

In briefly, this system can identify any polygons. It uses a computer vision system for that purpose. This identification is done while moving the polygon on the conveyor. Lot of industrial systems is used conveyor for moving their raw materials or productivity. So, this system can be used in many places in industrial environment. This computer vision software can be configured for identify a special polygon. So, this system can be used to sort each polygon shapes separately.

While moving a polygon on the conveyor camera gets the real time images and process it using computer vision software. To get a clear and stable images, conveyor need to stop under the camera. This is done by using laser beam. If laser beam is cut, external Arduino is identify it as object is present at the under of the camera. Arduino sends a signal to computer vision software over serial communication between Arduino and PC that run the computer vision software. Computer vision program identify the polygon and it sends a commant to Arduino to perform sorting system. Sorting system has rotatable plate. After Arduino sends the appropriate command to the sorting system, sorting plate is rotated and placed in front of the conveyor by a stepper motor to the exact place of pre-defined relevant polygon.





### References

https://www.instructables.com/  [1]


https://www.youtube.com/watch?v=4DbrWAGDADs  [2]

https://www.youtube.com/watch?v=BmNUY8BFvRY  [3]










   