Skip to content
 This repository
Explore
Gist
Blog
Help
@KatharinaXeniaKufieta KatharinaXeniaKufieta
 
 Unwatch 12
  Star 0
 Fork 0spaceappsnyc/SpaceSloth
EditNew Page
SpaceSloth Helmet
Katharina Xenia Kufieta edited this page a minute ago · 1 revision
 Pages 2
Home
SpaceSloth Helmet
 Add a custom sidebar
Clone this wiki locally

	 Clone in Desktop
Welcome to the SpaceSloth Helmet!

As a team of 6 people at the Space Apps NYC Hackathon 2015 we created a sensing helmet that would record and process measurements from and through

5 IR proximity sensors (4-30 cm range)
1 LIDAR Lite (Range: 0-40m Laser Emitter, Accuracy: +/- 0.025m)
1 Logitech camera
1 Arduino Uno
1 Intel Edison Board
1 Moto X Smartphone
1 LG Smart Watch
We implemented a working version of:

Reading the measurements of three IR Sensors through the Intel Edison Board and visualizing them on a server
Reading the measurements of the LIDAR Sensor on an Arduino Uno and sending those measurements to the Intel Edison Board via Serial RX & TX pins
Applying color object detection to the output of the camera and return the position and size of the object within each picture frame (used to track the Astronaut Sloth who was tagged with a piece of red cloth)
Vibrated the LG Smart Watch through the Moto X when an obstacle came closer
 Add a custom footer
Status API Training Shop Blog About
© 2015 GitHub, Inc. Terms Privacy Security Contact
