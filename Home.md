Welcome to the BAE305-SP25-Lab8 wiki!
# Lab Report for Lab 8 of BAE305 Spring 2025
# Lab 8: There's an App for That - App Development
* By: McKenzie Pickard and Philip Caldbeck
* 2 April 2025
# Summary
The goal of this lab was to develop a mobile application to remotely control a SparkFun Robot Car using Bluetooth Classic communication. Using MIT App Inventor, students learned a streamlined approach to app development, integrating hardware and software to create a functional remote control system.

Students assembled and tested the robot, which included motors, a motor driver, and a microcontroller. They then designed a mobile app to control movement via serial communication and later enhanced it for wireless Bluetooth Classic control. The app used simple single-character commands, such as 'F' for forward and 'B' for backward, to send instructions from an Android smartphone to the robot. The final result was a fully functional app that demonstrated key concepts in embedded systems, mobile programming, and wireless communication, while also building problem-solving and technical skills.

## Materials
* SparkFun Inventor's Kit:
   * RedBoard
   * Ultrasonic Sensor
   * Two Motors
   * 2 Wheels
   * Motor Driver
   * Velcro 
   * Battery Pack
   * Binder clip
* 4 AA Batteries
* Scissors
* A cable/adaptor to connect the smartphone to the RedBoard.
* An HC-05 Bluetooth UART Module
* A Computer running Arduino IDE, and Chrome Browser.
* A smartphone running an Android OS with the MIT AI2 Companion app installed

# Assembly Procedure

### Part 1 - Assemble and test your robot
* Use **Figure 1** as reference to build the robot. 
* Use the scissors to cut the Velcro into 3 pieces. 2 of them to stick the motors to the underside of the board, and 1 of them for the battery pack underneath the board as well. Format it as if you were building a car. 
* Connect the robot to your computer in Arduino IDE.
* Using the code from Lab 6, double check that the robot is able to move forward, backward, right, and left according to the commands sent via serial communications. 
* Add the AA batteries to the battery pack and put the binder clip on the front of the robot. This would be the end closer to the Ultrasonic Sensor. Make sure that the battery pack on the bottom of the robot doesn't touch the floor when the binder clip is installed. 

### Part 2 - Develop the App


## Test Procedures

# Results

**Figure 1: Robot Schematic**

<img src="https://github.com/user-attachments/assets/281bbf64-90d1-4533-a456-ad822e0faee3" width="700" height="500">

# Discussion
### Part 1 – Assemble and test your robot

What is the minimum speed that will move the complete car? We found this speed to be approximately 75. This is just enough for the car to progress forward without any assistance.

# Conclusion
The lab provided a hands-on experience in mobile app development using MIT App Inventor 2 to create a remote control for the SparkFun robot car. Through this process, we explored basic app design, integrating buttons and serial communication to control the robot via USB. This phase helped reinforce our understanding of how software interfaces with hardware, as we tested movement commands and adjusted speed settings for optimal performance. By manually sending commands through the Arduino Serial Monitor and later through our custom app, we gained insight into communication protocols and real-time debugging. Additionally, setting up the robot hardware, including motor connections and battery positioning, emphasized the importance of mechanical alignment and power management in robotic systems.

The second part of the lab focused on implementing wireless control using Bluetooth, which added an extra layer of complexity and functionality. By incorporating the HC-05 module, we successfully replaced the USB connection with Bluetooth communication, allowing for a more flexible and user-friendly remote control. The integration of Bluetooth in our app required modifying the communication structure, ensuring stable data transmission, and properly handling pairing procedures. Testing the system validated our app’s ability to send movement commands reliably, highlighting the efficiency of Bluetooth technology for short-range robotic control. Overall, this lab demonstrated the fundamentals of app-based hardware interaction, reinforcing both software development and embedded system integration skills crucial for real-world engineering applications.
