# Lab 1 Classes

***

## Agent
Base class for an agent, our moving AI
### _Properties_
Has a reference to environment : Environment
### _Functions_
Moves Spheros around

***

## Environment
Base class that knows about everything else that is not the agent
### _Properties_
Has fields : Field[]
### _Functions_
Can be queried (by Agent) for cumulative field effect at a point

***

## Field
Base class for fields
### _Properties_
Scalar strength
### _Functions_
Get field effect at any point

***

## RepulsorField : Field
Represents obstacle that pushes the agent away

***

## AttractorField : Field
Represents the goal that draws the agent in

***

## _CustomFields_
* push (right?)
* Speed trap
* Confusion fog
* Elevator with color
* Color-change checkpoints

