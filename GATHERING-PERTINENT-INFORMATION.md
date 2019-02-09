
**INTRODUCTION**

Due to the increase in demand of the manufacturing and marketing,it is required to fulfill the needs of fast manufacturing which is very difficult only by human workers alone.So the automated machines help us in these cases.With this need,we have come up with the sorting machine which sorts the materials or things based on colour and shape.This machine makes human work much more easier and faster.By this we can ensure errorless work.

**EXISTING SOLUTIONS TO THE PROBLEMS**

1.Sorting materials by size.


 





2.Sorting materials based on colour.[1]

* 
![](https://cdn.instructables.com/FRH/N22D/IX0PVUT1/FRHN22DIX0PVUT1.RECTANGLE1.jpg)

fig(a).Candy sorting machine


 * 
![](https://cdn-blog.adafruit.com/uploads/2014/04/candy-sorting-machine.jpg)

fig(b).Gems sorting machine.

 Sometimes things just get to you, like those pesky bags of randomly assorted candies. [Torsten] decided to build a sorting machine capable of sorting Skittles or M&Ms into separate cups by color at around 80 pieces per minute. It’s a great implementation, using an Arduino Duo. He based the code on the principles of a finite-state machine, in order to make it as quick as possible.

It works as you would expect: When a candy piece is loaded, the color is determined using an RGB sensor. A 360-degree servo is used to move the chute to the proper position, and interestingly, the system preemptively releases the candy before the chute is in position in order to maximize the speed. 


This machine separates the materials based on colour.

**DIY PROJECTS**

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

While moving a polygon on the conveyor camera gets the real time images and process it using computer vision software. To get a clear and stable images, conveyor need to stop under the camera. This is done by using laser beam. If laser beam is cut, external Arduino is identify it as object is present at the under of the camera. Arduino sends a signal to computer vision software over serial communication between Arduino and PC that run the computer vision software. Computer vision program identify the polygon and it sends a command to Arduino to perform sorting system. Sorting system has rotatable plate. After Arduino sends the appropriate command to the sorting system, sorting plate is rotated and placed in front of the conveyor by a stepper motor to the exact place of pre-defined relevant polygon.

**List of Components**

Sl.No.|COMPONENTS USED|WORKING PRINCIPLE
-|-|-
1.|Battery|Source of electricity
2.|Adapter|Supplies required amount of electricity 
3.|Arduino|Required for programming and controlling 
4.|Servo motor|Mechanical rotations with certain angles 
5.|DC motor| mechanical rotations 
6.|Bread Board|Used to connect all the wires 
7.|Switches|Used to connect and disconnect the circuits 


# Description of Components



 **Battery**


The battery is the main source of electric energy which helps in all operations in our projects.  

![](https://camo.githubusercontent.com/42a86af1acf511b7bb9b55ffe9bf11884bab6dbf/68747470733a2f2f656e637279707465642d74626e302e677374617469632e636f6d2f696d616765733f713d74626e3a414e643947635149474153675636724662524879675155512d4e487753436a494a6e372d6b537831706e6d56527669743764515434516d65)

fig(1).Battery

**Nuts and Bolts** 

Their primary function is to hold things or components together.
It provides mechanical support.

![](https://camo.githubusercontent.com/4352c8e4f5bca9cef429648a7873dc08b84af174/68747470733a2f2f656e637279707465642d74626e302e677374617469632e636f6d2f696d616765733f713d74626e3a414e64394763537977705638516e367045696642444b46634e5878587364636551422d62796f6c4d726532414c712d674f6146726a6d5447)

fig(2).Nuts and Bolts

**Servo motors** 


Servo motor is used to adjust the angle.In our project it is used to put the objects in different places by different angles.Servo motor is a rotatory actuator or linear actuator that allows for precise control of angular or linear position ,velocity and acceleration .It consists of a suitable motor coupled to a sensor for position feedback.   

![](https://camo.githubusercontent.com/40b0d139c28dbc10557b94f3c1dd24c3205d6dd7/68747470733a2f2f656e637279707465642d74626e302e677374617469632e636f6d2f696d616765733f713d74626e3a414e6439476352313066794b324a68334f364a596d74696a672d6d7967436666686967714a392d66454b53646732625878314b6c71453077)

fig(3).Servo motors

**Cables**


They are used to connect Arduino Uno , Arduino Mega or any board with the USB female A port of a computer.

![](https://camo.githubusercontent.com/70f02489aecf805423034f9bb1f5a72ad61575a2/68747470733a2f2f656e637279707465642d74626e302e677374617469632e636f6d2f696d616765733f713d74626e3a414e6439476354307a61557645596e4678762d4d72666c32525155373667494e4e61535966613732596c5a74547744703472704734756b4b)

fig(4).Cables

**Arduino** 

Used to write and upload computer code to the physical board. It contains everything needed to support the micro=controller, simply connect it to a computer with a USB cable or power it with AC to DC adapter or battery to get started. They are equipped with sets of digital and analog inputs/outputs pins that may be interfaced to various expansion boards or breadboards and other circuits.The boards feature serial communications interfaces,including Universal Serial Bus on some models,which are also used for loading programs from personal computers. 

![](https://camo.githubusercontent.com/d4c80354949731c6213bc56b67f538e4186e510e/68747470733a2f2f656e637279707465642d74626e302e677374617469632e636f6d2f696d616765733f713d74626e3a414e6439476354306c5451624a4178566b5f334c4541616d4e752d46675479596b5a4379524a45696b44747a2d6c59484d5f74764231356d5477)

fig(5).Arduino

**Conveyor belt**


Belt conveyor technology is also used in conveyor transport.It is used to transport the materials for further sorting.

![](https://photos.gograph.com/thumbs/CSP/CSP993/new-conveyor-isolated-on-white-drawing_k15147010.jpg)

fig(6).Conveyor Belt

**Sensors**                                     


IR sensors are used in  our project.These sense the object if any.These pass infrared rays to detect the object.An IR sensor can measure the heat of a object as well as detects the motion . 

![](http://www.marvinsafe.com/wp-content/uploads/197-best-diy-arduino-ponents-images-on-pinterest-ir-sensor-arduino-150x150.jpg)

fig(7).Sensor

**Acrylic Sheet** 


Acrylic sheet, because of its impact and corrosion resistance, is an ideal choice for robotic arm and the covering of the machine. 

![](http://media.gettyimages.com/vectors/acrylic-vector-empty-plastic-holder-for-business-card-vector-id626246320?s=170x170)

fig(8).Acrylic Sheet
 
 **DC Motor**


DC Motors are used for portable power tools and appliances. 30 rpm 12V DC geared motors are used for robotics applications.They are used in conveyor belt,to move it clockwise or anticlockwise.A DC motor is any of a class of rotatory electrical machines tat coverts direct current electrical energy into mechanical energy.  

![](https://media.istockphoto.com/photos/small-dc-motor-gear-on-isolated-white-backgroud-picture-id671415866?s=170x170)

fig(9).DC motor

**ADAPTER**


An adapter is a type of external power supply,often enclosed in case similar to an AC plug.Other common names include plug pack,plug-adapter,adapter bloc,domestic mains adapter,wall wart ,power brick.Adapters for battery-powered equipment may be described as charges or recharges.

 ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRVVfuSdB_7z5wLayhCyQkQimzDWtKD_jhhZRQ0uiErjUSM1ulKTA)

fig(10).Adapter

**STEPPER MOTOR**



A stepper motor or step motor or stepping motor is a brushless DC electric motor that drives a full rotation into a number of equal steps.The motor's position can then be commanded to move and hold at one of these steps without any position sensor for feedback, as long as the motor is carefully sized to the applications in respect to torque and speed.

 ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRLcaNINsbtMb45Y4RP0EzrmbZ4oRLOm6pJ1RJ2RyiipWm7Ilpd)

fig(11).Stepper Motor

**Bread board**

A bread board is construction base for prototyping of electronics.Originally it was  literally a bread board ,a polished piece of wood used for slicing bread.In the 1970s the solderless breadboard became available and nowadays the term "breadboard" is commonly used to refer to these

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTZfvRVRqOnhGwOy5927qx_xfzKzvDeC-K6ykTq6WD7TRdDQJ2l)

fig(12).Bread Board

**POTENTIOMETER 10k**

A potentiometer is a three-terminal resistor with  a sliding or rotating contact that forms an adjustable voltage divider.If only two terminals are use,one end and the wiper,it acts as a variable resistor or rheostat.The measuring instrument called potentiometer  is essentially a voltage divider used for measuring electric potential.

![](https://www.elprocus.com/wp-content/uploads/2017/03/potentiometer2.jpg)

fig(13).Potentiometer

### References

https://www.instructables.com/  [1]


https://www.youtube.com/watch?v=4DbrWAGDADs  [2]

https://www.youtube.com/watch?v=BmNUY8BFvRY  [3]










   