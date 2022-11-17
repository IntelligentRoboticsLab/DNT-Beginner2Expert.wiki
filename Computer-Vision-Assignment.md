By now you should have a pretty good understanding of the basics of Python. In this part you will use your Python knowledge and learn about computer vision to program something on the robot! The goal of the assignment is to get the robot to follow an orange ball. Before you get to that part you will first use computer vision to detect an orange ball. 

## Setup
[pyNaoqi Setup Guide](https://github.com/IntelligentRoboticsLab/DNT-Beginner2Expert/wiki/pyNaoqi-(and-dependecy)-Setup-Guide)

## Overview
The assignment can be found in the repository of this git. In the folder python_tutorials, there is a folder "computer vision". This folder contains a directory for where you'll work on the assignments, an already completed version with answers and some images, which will be used.
### 1. Orange Ball
For this part of the assignment you will work in orange_ball.py. The assignment has three ways of testing your code.
1. Test your code on the images in the folder "imgs".
2. Test your code on the webcam.
3. Test your code on the robot.

It is best to start with the images as you can run your code without needing a robot.
If you get your code to work on the images, you can implement the functions for the webcam and and the robot.
In the main function you can make it so that you can switch between the different camera types depending on the value of CAMERA_TYPE.

### 2. Ball Tracker

Only after you have completed the previous part you can move on Ball Tracker. Here you will make use of your previous work and apply it to actually following the ball and trying to perform a kick. This will show you some of the basics of how you can interact with the robots walking abilities.
