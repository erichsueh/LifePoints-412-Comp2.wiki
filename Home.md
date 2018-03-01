## RaceBot Lab Report

### Objective:

To program a robot to follow a a track going counter-clockwise, while staying within two lines to denote the track. The track is shown below as follows.
![](https://github.com/erichsueh/LifePoints-412-Comp2/blob/master/P1000211.JPG?raw=true)

### Background:
We're given a robot part of the TurtleBot 2 Family, specifically the TurtleBot2

![](http://www.turtlebot.com/assets/images/turtlebot_family.png)
We're also given a Asus Xtion Pro sensor which can both record RGB images and a depth image. It also has about a view of 58 degrees horizontal and a 45 degree vertical view.

However, we shrunk the base down until it's only one layer, for both the camera and the laptop to sit on top of. That unfortunately created some unforeseen problems. When the robot decelerated fast, the laptop would bump into the camera and reduce the field of view that the robot had. After this problem is repeated too many time, the robot would only be able to see the ground and nothing else, causing it to crash into walls and other things as it has "no vision". This problem was fixed by moving the camera to the bottom of our robot and thereby causing a very small and stable robot. 

### Initial Ideas:
 i'll leave these two sections to you
Reinforcement learning was going to be the main algorithm behind it. Our original plan included the use of 

### Problems with Initial:

### Final Solution:
Our solution is split into a two sections. The first section is considered the image segmentation phase.
It is the code below where we take only the images that are below a certain point and only if they're white enough. Then we segment that three times for our three different midpoints. On for the right, one for the left and one for the middle. The code below shows us the procedure.
![](https://cdn.discordapp.com/attachments/189921427716046848/418673594080559104/unknown.png)

We split the next part into multiple cases.

Case 1:
Nothing is detected:

In that case, we would go forward with a little bit of a turn in hopes that we were still on the course. 

Case 2:
Only right side detected:
In this case we would turn left while moving forward at full speed in order to decrease the time per lap.

Case 3:
Only left side detected:
Like the case above, we would go as fast as we could while turning right a little bit. 

Case 4:
If we detect Left and Right:
We would go forward as quickly as we could.

Case 5:
Only Middle Detected:
We would go forward assuming that it can only see both sides of the lane

Case 6:
Left and Middle Detected:
This case we would decrease our speed while maximizing our turn to the right.

Case 7:
Right and Middle Detected:
This case we would decrease our speed while maximizing our turn to the left.

Case 8:
If all 3 are detected:
Assume that the line is right in front of us, so we turn super hard while trying to maintain a respectable speed. 

### Results:
The robot worked exceptionally well as you can tell by the video below
On average, the robot ran around the course at about 15-20's per lap.
https://youtu.be/lUxzxe5--Vo


Hey Matt, if you see this here's the link to the slides:
https://docs.google.com/presentation/d/1XDH3eHRwNHhYWwaYCYPw78n6xrVc1z7yr15jBFq23SM/edit#slide=id.g34427b0eae_0_288