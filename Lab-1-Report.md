##Fields
###Attractor Field
The attractor field, or goal, draws the sphero agent from anywhere in the camera's field of view. It is programmed to attract the agent at a uniform speed until it gets very close, where the attraction drops off with the agent's proximity to the goal's center. This slowdown within a tight circumference helps the agent avoid overshooting the center of the field. We found that due to the orientation of the system, it was necessary to invert the X axis for forces to operate in the expected direction.
###Repulsor Field
The repulsor field pushes the sphero away from its center when it gets close enough. Unlike the attractor field, it has a limited range, and will not push on the agent unless it is within that radius. The push also gets stronger the closer to the center of the field the sphero gets. Like with the attractor field, the X force is inverted to go the right direction.
###Windy Field
The windy field is our creative field. It is set up to "blow" the sphero in a certain direction when it gets close. The windy field has a square range set up around itself as its area of impact, and it exerts a force, determined by the strength variable in the constructor, in the Y direction on the sphero when it intrudes on this area from any direction. It is a version of what the slides call a uniform field. To be more versatile, this could be redesigned to also take an orientation variable, so that the wind direction can be changed more easily.

##Evaluation of other team (Team Lambda)
##Obstacle
The obstacle field for Team Lambda is set up to allow obstacles within the route. The point of the obstacle id for there to be certain obstacles for sphero to dodge as it is going to the goal.It is designed on an x and y coordinate system so sphero know when it is approaching the obstacle and to go around it. 

##Tangent
The tangent field is lambdas custom field. The point of the tangent field is to create a field where when spheros is placed outside of it, it will orbit the field indefinitely. If the sphero is placed in the center of the field it will immediately be kicked out and start to orbit the field. In the code they have sphero one out side of the position of the field so that it will keep orbiting.

##Magnet
Magnet is a field that is used to draw closer to the field. It is used in tangent so that it sphero won't drift off further from the field and it will just keep orbiting the field.

##Goal
Goal is used just like our attractive field which allows sphero to find the goal. It is spheros ultimate destination.

##Time spent
Chris - about 7 hours

Jesse- About 6 hours

##Suggestions
There were several aspects of this lab that could use some fine-tuning. First, a more in-depth understanding and explanation of the spheros and how to connect to them would be very beneficial. A mention of the need to have an accurate MAC address in place in the portion of the assignment details that talks about connecting to the robots (currently labeled "Running the robot control programs") would help a lot with this, because it was easy to think that the connection was based on proximity without that information being bundled there. 

##Tests
https://www.youtube.com/watch?edit=vd&v=LIKvwPrB63Q

a. We ran a lot of tests with sphero and our code. It is all laid out in the youtube video. Our obstacles proved to be very effective. We were pleased with the ultimate result.

b. Our obstacle configuration worked very well compared to the other groups. We set up the same configurations and our obstacles proved to do very well.

c. Haven't done yet

##Additional work
Ontario will you add this about your 3d potential fields
