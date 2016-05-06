##Fields
###Attractor Field
The attractor field, or goal, draws the sphero agent from anywhere in the camera's field of view. It is programmed to attract the agent at a uniform speed until it gets very close, where the attraction drops off with the agent's proximity to the goal's center. This slowdown within a tight circumference helps the agent avoid overshooting the center of the field. We found that due to the orientation of the system, it was necessary to invert the X axis for forces to operate in the expected direction.

###Repulsor Field
The repulsor field pushes the sphero away from its center when it gets close enough. Unlike the attractor field, it has a limited range, and will not push on the agent unless it is within that radius. The push also gets stronger the closer to the center of the field the sphero finds itself. As with the attractor field, the X units are inverted to go the proper direction.

###Windy Field
The windy field is our creative field. It is set up to "blow" the sphero in a certain direction when it gets close. The windy field has a square range set up around itself as its area of impact, and it exerts a force, determined by the strength variable in the constructor, in the Y direction on the sphero when it intrudes on this area from any direction. It is a kind of uniform field. To be more versatile, this could be extended to also take an orientation variable, so that the wind direction can be changed easily.

##Evaluation of other team (Team Lambda)
###Obstacle
The obstacle field for Team Lambda is set up with obstacles in the route. The aim is for there to be certain obstacles for sphero to dodge as it is going to the goal. It is designed on an x and y coordinate system so sphero knows when it is approaching the obstacle and goes around it. 

###Tangent
The tangent field is Team Lambda's custom field. The point of the tangent field is to cause the sphero to orbit the field indefinitely. If the sphero is placed in the center of the field it will immediately be kicked out and start to orbit the field. In the code they have sphero positioned on the outside of the field so that it will keep orbiting.

###Magnet
Magnet is Team Lambda's field that is used to draw sphero closer to its center. It is used in the tangent field so that the sphero won't drift away from the field instead of orbiting the field.

###Goal
The goal is used just like our attractive field which allows sphero to find the goal. It is sphero's ultimate destination.

###Code analysis
Both of our teams created a base Field class for the other fields to inherit from. Both teams also had two methods in each of the fields, the initializer and a method to get the forces the field was exerting on the sphero. Though our styles were different, both teams took very similar approaches to coding their solutions.

##Time spent
Chris - about 8 hours

Jesse- about 6 hours

Ontario- about 10 hours

##Suggestions
There were several aspects of this lab that could use some fine-tuning. Mainly, a more in-depth understanding and explanation of the sphero and how to connect to them would help teams get started faster. A mention of the need to have an accurate MAC address is essential information for the lab details, where it talks about connecting to the robots (currently labeled "Running the robot control programs"). Otherwise it is easy to think that the connection is based on proximity without that information being included.

##Tests
https://www.youtube.com/watch?edit=vd&v=LIKvwPrB63Q

A. We ran a lot of tests with sphero and our code, demonstrated in our youtube video. Our obstacles proved to be very effective and we were pleased with the ultimate result. There is room to consider different obstacle types, like tangential fields or bouncing away from the center more softly. Our current repulsors mimic a pinball bumper.

B. Our obstacle configuration worked very well compared to other groups. We set up their configurations and our code proved to do very well with it. Ours gets a little closer in on the obstacles than some, because of our field's strength formula and maximum radius, but it still performs.

C. We didn't have anyone run their code against our obstacle patterns, because as far as we can tell, they have all already done this.

##Creative Extension
We applied potential fields to virtual spaces, eventually navigating a space probe through a virtual asteroid field, and benefitting our sphero agent in the process.
http://bit.ly/NavigatingAsteroids

I was so excited by the simplicity of potential fields navigating a simple agent in class that I implemented it quickly in 2D in Unity, an industry standard game engine. It was only a simple step from there to animate the system by moving the goal and fields in 2D. The moving goal would be more interesting if the agent’s speed weren’t graduated so that it never catches up. The moving obstacles are already very interesting since they can “surprise” the agent from behind and shove it out of the way.

The advantage of a game engine for this setup is the flexibility to extend easily into 3D space and move obstacles there as well. Our video shows progressively more interesting scenarios tried out on the virtual probe. It was very interesting to leave a rendered trail so the agent’s path could be analyzed after traversal.

The virtual implementation was also useful to our sphero agent. We noticed that the virtual agent ran much better than the sphero, since the virtual potential fields were simply and clearly developed in a “clean” environment. After getting the sphere to work reasonably well, we gave our space probe navigation to the sphero and he operated much more reliably. Our sphero is actually a space probe at heart now.
