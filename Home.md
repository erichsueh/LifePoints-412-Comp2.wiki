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


### Results:
The robot worked exceptionally well as you can tell by the video below
On average, the robot ran around the course at about 15-20's per lap.
https://youtu.be/lUxzxe5--Vo


Hey Matt, if you see this here's the link to the slides:
https://docs.google.com/presentation/d/1XDH3eHRwNHhYWwaYCYPw78n6xrVc1z7yr15jBFq23SM/edit#slide=id.g34427b0eae_0_288