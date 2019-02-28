# Lab 6 - Simple Robot Sensing and Movement 

# By: Kayla Danicki and Truc Nguyen
# Summary
With the completion of this lab, the goal was to explore sensors and their implementation to control a simple robot’s movement.  Specifically, for this lab, the goal was to use line sensors and arduino to code the movement of a car. These movements included forward, backward, and turning motion. Eventually, some of this motion was then controlled via the reading of the line sensor. 
# Materials
* Arduino Car with line sensors (Assembly described in previous lab report)
* Micro USB for connection of arduino to computer
* Computer with arduino software
* White floor tile 
* Black tape 
* Flashlight
# Assembly Procedures
Part 1: 20/20 Vision
1. Assemble the robot as described in previous lab report
2. Power on the robot
3. Make sure that the line sensors are attached. 
4. Record the voltage signal produced by the sensor with varying light by placing a lead of the digital multimeter on the 5V and Ground. The varying light includes ambient, bright, and dark. To set the ambient light, record the signal when the line sensor is against the black table surface. To set the bright light, direct the flashlight towards the line sensor. Finally, to set the dark light, place your finger over the line sensor. 
5. Record all of the read voltages for the lights above for each line sensor. Create a table for the left and right line sensor that displays the read voltages for each light setting. 
6. Place the robot on the ground with the line sensor above the white tile. 
7. Read and record to the table described above, the voltage produced by each line sensor.
8. Move the robot so that the line sensor is above the black electrical tape. 
9. Read and record to the table described above, the voltage produced by each line sensor. 
10. Create a program that will read and display the values of the sensors in separate columns on the serial monitor. Then modify the code so that an “X” is displayed before the sensor value if over tape and “O” if not. (The modified code is below)

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab06/blob/master/Display.png)

Part 2: Move It, Move It 
1. Write a code that will control both motors. 
2. Change the code so that the robot will move forward at 3 different speeds; slow, medium, and fast.
3. Change the code so that you find the minimum output for the robot to move foward.
4. Using the code created above, allow the robot to move forward 10 feet, or 10 tiles. Measure the time it takes the robot to reach 10 feet (for each speed).
5. Record the time it takes to reach 10 feet in a table. 
6. Create a new code that will make the code turn right, left, reverse, Adapt this code so that the robot will drive in a square, or make four left turns. 

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab06/blob/master/Square1.png)
![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab06/blob/master/Square2.png)

7. Create a new code that will make the robot move forward 10 feet then backwards 10 feet. 

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab06/blob/master/FandB1.png)
![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab06/blob/master/FandB2.png)

8. Create a new code that will make the robot drive forward for 5 feet and then stop when it reaches a piece of electrical tape. 

![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab06/blob/master/TapeStop1.png)
![](https://github.com/trucnguyen297/BAE305-Sp2019-Lab06/blob/master/TapeStop2.png)

# Test Equipment
* Digital Multimeter 
* Stopwatch 
# Test Procedures
How did you test the system to get your results
# Test Results
The results achieved were the expected outcomes of this assignment:
![](https://raw.githubusercontent.com/trucnguyen297/BAE305-Sp2019-Lab06/master/lab6.png)

10 feet running backward, and 10 feet running forward

Running forward and stopping when the robot censored the black tape
# Discussion
The whole purpose of this lab is to practice coding a control system to run an already assembled robot moving slow/fast, turn left/right, straight/circle, or backward/forward. We were able to accomplish the task and succeed in coding to make the car response to our program correctly. However, while coding, there were some coding issues were incurred. Some issues we had were the two motor-wheels did not rotate at the same speed; sensor value setup was not correct; initial constants were missing; drained batteries due to over long-time cable plugged-in. It's possible that the issues happened because we did not have much experience with coding Arduino boards. Therefore, this assignment is a good practice and study for us to gain experience for future task. 