**NAME OF SUB SYSTEM 2:** SINGLE FEED

**Fabrication Plan**

In sprint two,the pearls are fed out of the drum one by one ,and the single feed is made from acrylic sheet of diameter 5 cm,which takes the single pearl in the hole made on the single feed,with the the help of servo motor,the single feed is turned to 90 degrees.The RGB sensor senses the color of the pearl, and after that it is turned to next 90 degrees, the pearl is let out of the single feed and further process is continued. 

**INTERACTION DETAILS**

**Interaction of sub system 1 with other two sub systems**

||Sub system 2|Sub System 3|
-|-|-
Energy Interaction|0|1
Data Interaction|0|1
Material Interaction|1|1
Spatial Interaction|0|0

**FABRICATION TESTING**

FUNCTION|INPUT|WORKING|REQUIRED OUTPUT|STATUS|
-|-|-|-|-
motion of servo|servo angle|the servo takes the pearl rotates to 90 degree in 1 sec and senses the color waits for 2 sec then turns in 1 sec|time lapse |working
sensing color|RGB sensor senses the color|ends the command to servo to change the path|should change the path|working