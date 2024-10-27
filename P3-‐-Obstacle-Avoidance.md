# Goal
The objective of this practice is to implement the logic of the VFF (Virtual Force Field) navigation algorithm in a racing car. This algorithm will guide the car to reach the finish line while avoiding obstacles.

# Implementation
To implement this algorithm, we need to obtain three force vectors: the target vector, the obstacle vector and the direction vector. 

## Target Vector
To obtain this vector we need to take into account some of the functions we are given.
First, we have the functions that help us determine the position and orientation of the robot.
```python
    HAL.getPose3d().x
    HAL.getPose3d().y
    HAL.getPose3d().yaw
```
Next, the target position in absolute coordinates.
```python
    target = GUI.getNextTarget()
    target.getPose().x
    target.getPose().y
```
And a function that converts absolute coordinates to relative: ```absolute2relative(x_abs, y_abs, robotx, roboty, robott)```.

Now we have everything we need to calculate the vector that goes from the car to the target. Finally, to prevent the vector from having an excessive magnitude when the car is far from the target, I established a magnitude limit of 3.

## Obstacle Vector
To get this vector we need the laser data to create a vector for each reading and then sum them all up to obtain a single obstacle force.
To start with, we obtain the laser data using ```HAL.getLaserData()``` and then get the distance and the angle of each reading with the function ```def laser_data_parsed()```. 

In my case, instead of vectorizing each reading, I only consider the readings that are in front of the robot and not those on the sides so that, obstacles that the robot has already passed or the walls on the sides are not considered obstacles. This helps to prevent unnecessary oscillations.
To calculate the magnitude of each vector, the correlation between the repulsive force and the distance to the obstacle must be inversely proportional.

Now we can sum all the vectors and verify that its magnitude does not exceed the established limit.

## Direction Vector
This vector indicates the direction in which the car should go and is obtained simply by adding the two vectors mentioned earlier: the attraction force from the target and the repulsion force from the obstacles.
```python
    # Car direction (black line)
    car_force[0] = K_ATTR * target_force + K_REP * obs_force
```
`K_ATTR` and `K_REP` are parameters to balance the influence of both forces.

Now we can display all forces with the funcion ```GUI.showForces(target_force, obs_force, car_force)```

## Car's movement
For the linear and angular speed I have chosen to use constants because if it depended on the intensity of the forces, it would exhibit rather irregular behavior as it approaches a waypoint. However, if the robot's direction indicantes that it should go forward, the linear speed increases.

# Execution
In the following video, we can observe the result: [Video](https://www.youtube.com/watch?si=6SraBWGU9-MIGQlP&v=UnZZBkXPb0A&feature=youtu.be)