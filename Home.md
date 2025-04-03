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
* Resistors (1kΩ and 2kΩ)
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
* Log into App Inventor 2 Web-based tool and open a new project 
* In the Designer environment insert one button to initialize the serial communication. Then, insert a label to display any communication strongly received from the Arduino. 
* Add in 5 more buttons labeled forward, backward, right, left, and stop. Add in a slider function as well, this will be used to control the speed. 
* You are able to change the format of the buttons if you want to under the Layout tab on the left hand side. On the right side, click on the slider tab and change the width from Automatic to Fill Parent. When using the App later, this makes it easier to change the speed on the slider as it is bigger.
* In the Connectivity Section, add in a serial component. In the Sensors Section, add in a clock component. If done correctly, you should see it underneath the phone under “Non-visible components”.
* Switch to the Blocks environment. Label the first button Open_Ser, Serial1 for the serial component, and ReadFromArduino for the clock. To do this, click on the component and click Rename on the left hand side. 
* Using **Figure 2**, add in the blocks to establish the communications after pressing the serial communication button. 
* Each block is color coded so that it matches with the tabs on the left, so it makes it easier to find each of them when following along with the figures. Some of the blocks such as “set Serial1 . BaudRate” are going to be under their components. The one previously mentioned is under Screen1, slider1 tab. 
* CommStatus and LabelDataArduino should be a label on the designer part of the app. 
* Use the block “call serialObject. WriteSerial.data” and a regular text block to send the commands to the RedBoard. 
* Use **Figure 10** as reference for the commands for each of the buttons. 
* Once finished, click Build>Android App. (apk) and use the QR code to install it on your phone to test it. You will have to use the adapter and the regular Arduino cable to connect your phone to the RedBoard. Connect the battery pack as well and test the app.
* Use **Figure 3** as reference for what the app should look like overall in the Designer part.

### Part 3 - Wireless Remote
* In this part, we are trying to connect the Android Cell Phone to the robot using Bluetooth serial communications. 
* Use **Figure 11** to input the HC-05 module, the 1kΩ -2kΩ  voltage divider.
* Open Arduino IDE and pull up your robot code from Lab 6. 
* Input **Figure 4** at the beginning of your sketch, before the setup function. 
* Input **Figure 5** inside the setup function. 
* Replace the line if (Serial.available ()> 0) conditional with **Figure 6** inside the loop function.
* Add in **Figure 7** at the very end of the sketch. 
* In the App Inventor 3, save a copy of the previous app, give it a description. 
* In the designer environment, add BluetoothClient from the Connectivity section. In the User Interface section, add a ListPicker object. 
* In the User Interface section, add a Label object. 
* Download the GetApiLevel file. In the Extension section, click the link Import Extension and import the file. Add the GetApiLevel object. 
* Add TinyDB object from the Storage section. 
* In the Blocks environment, add the blocks from **Figure 8**. BluetoothPicker is the ListPicker and StatusLabel is the label added for the Bluetooth control. 
* For each of the buttons, replace the “call serialobject.WriteSerial” block with a “call BluetoothClient.SendText” block as shown in **Figure 9**. Make sure to include the new line command “/n” as it is used by the Arduino code to identify the end of the sent command. The global variable Speed is used to store the bot speed value, you can use your variable name or not use a variable. 


# Results

**Figure 1: Robot Wiring Schematic**

<img src="https://github.com/user-attachments/assets/281bbf64-90d1-4533-a456-ad822e0faee3" width="700" height="500">

**Figure 2: User Interface Screen**

<img src="https://github.com/mckenzie-pickard/BAE305-SP25-Lab8/blob/main/App%20screenshot.png" width="400" height="700">

**Figure 3: Assembled Code Blocks**

<img src="https://github.com/user-attachments/assets/a0b00331-2dcb-4e2d-b4ed-b1829b9f7eb4" width="500" height="400">

**Figure 4: Assembled Code Blocks**

<img src="https://github.com/user-attachments/assets/bc506da7-39bf-4997-baee-f9da96e74fc1" width="500" height="500">

**Figure 5: Assembled Code Blocks**

<img src="https://github.com/user-attachments/assets/83685021-381a-46f0-8437-644818f52882" width="900" height="500">

**Figure 6: Assembled Code Blocks**

<img src="https://github.com/user-attachments/assets/afe65203-871a-4dfd-b069-a156641ef11e" width="500" height="500">

**Figure 7: Robot Wiring Schematic with Bluetooth Control Added**

<img src="https://github.com/user-attachments/assets/7689b187-bf61-4b24-aa13-2aabdb3ef622" width="650" height="500">

**Figure 8: Arduino IDE code**
~~~~
#include <SoftwareSerial.h>

SoftwareSerial mySerial(2, 3); // HC-05 Tx connected to Arduino #2 & HC-05 Rx to Arduino #3

const byte numChars = 6;       
char receivedChars[numChars];  // an array to store the received data
char tempChars[numChars];

char botDir[1];         // char type variable for the direction of the robot
//                         botDirection[0] = 'f' (forward), 'b' (backwards)
//                         'r' (right), 'l' (left), 's' (stop)
int botSpeed = 0;           //stores the speed of the whole robot
boolean newData = false;
~~~~
**Figure 9: Arduino IDE code**
~~~~
void setup()
{
  mySerial.begin(9600);       //Default Baud Rate for software serial communications
~~~~
**Figure 10: Arduino IDE code**
~~~~
 recvWithEndMarker();
  if (newData == true)
  {
    strcpy(tempChars, receivedChars);
    parseData();
    motorSpeed = botSpeed;
    newData = false;
    Serial.println(botDir[0]);
    Serial.println(motorSpeed);
   
  }
~~~~
**Figure 11: Arduino IDE code**
~~~~
/********************************************************************************/
void recvWithEndMarker() {
    static byte ndx = 0;
    char endMarker = '\n';
    char rc;
    while (mySerial.available() > 0 && newData == false)
    {
      rc = mySerial.read();

      if (rc != endMarker)
      {
        receivedChars[ndx] = rc;
        ndx++;
        if (ndx >= numChars)
        {
          ndx = numChars - 1;
        }
      }
      else
      {
        receivedChars[ndx] = '\0'; // terminate the string
        ndx = 0;
        newData = true;
      }
    }
}
/*****************************************************************************************/
void parseData() {      // split the data into its parts

    char * strtokIndx; // this is used by strtok() as an index

    strtokIndx = strtok(tempChars," ");      // get the first part - the string
    strcpy(botDir, strtokIndx); // copy it to messageFromPC
 
    strtokIndx = strtok(NULL, " "); // this continues where the previous call left off
    botSpeed = atoi(strtokIndx);     // convert this part to an integer
}
~~~~

# Discussion
### Part 1 – Assemble and test your robot

**What is the minimum speed that will move the complete car?**

We found this speed to be approximately 75. This is just enough for the car to progress forward without any assistance.

# Conclusion
In this lab, we gain practical experience in developing a simple app using the MIT App Inventro 2 website to create a remote control car. Through this process, our team learned about basic app design, integrating buttons, and serial communication needed to remotely control the robotic car. We were able to see the interaction between software and hardware. Our app contains features that allow the user to move the car and adjust speed settings. We initially sent commands through the Arduino Serial Monitor, but with the addition of Bluetooth, we are able to control the car via an android cell phone.

The second part of this lab centered around further implementing the Bluetooth capability. We used a HC-05 module, which effectively replaces the USB connection, allowing for a more flexible and optimal driving experience and improves the ease of use for the user. By establishing a stable pairing, we were able to remove the USB cable which frequently weighed the robotic car down and limited its range and performance significantly. Although we were unable to test our assembled app, if we had access to an Android phone, we could certainly examine the functionality and fix any issues that arise. Overall, this lab illuminated the fundementals of app design and software/hardware interactions which is extremely common and applicable to modern engineering applications.

