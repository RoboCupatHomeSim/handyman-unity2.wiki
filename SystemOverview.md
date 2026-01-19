The system overview of the Handyman is described below.

# System Configuration

The system configuration for this competitive challenge is outlined below.

![System](https://github.com/RoboCupatHomeSim/handyman-unity2/wiki/images/handyman-system.jpg)


The Windows computer runs the Handyman app. The Handyman app has been created in Unity.  
The Ubuntu computer runs the rosbridge server, the SIGVerse rosbridge server, and the robot controller created by the competition participants.

The Handyman app and robot controller communicate through the basic rosbridge server, but communication with a large amount of data (sensor data, etc.) is transmitted through the SIGVerse rosbridge server.

In the Handyman app, robots move in accordance with the instructions from the robot controller when the human avatar issues commands to the robot.
The robot controller sends ROS messages such as Twist and JointTrajectory to the Handyman app to move the robot in the Handyman app.

The Handyman app distributes JointState, TF, sensor information, and other ROS messages at a regular interval to the Robot Controller.


# Flow of the competition

The flow of the competition is outlined below.
1. Launch the robot controller, the SIGVerse rosbridge, etc. on the Ubuntu side.
1. Launch the Handyman app on Windows side.
1. Initialize the position and direction of the robot and object to grasp.
1. The avatar sends the **"Are_you_ready?"** message to the robot, and the **"Environment"** message is sent at the same time.
1. The robot sends the **"I_am_ready"** message to the avatar.
1. The avatar sends **"Instruction"** message to the robot.  
(e.g.: Go to the XXXX, grasp the YYYY and bring it here.)
1. The robot moves to the room for instruction.
1. The robot sends the **"Room_reached"** message to the avatar.
1. The avatar checks the first statement.  
If successful, points are awarded and the challenge moves on to the next task.  
If unsuccessful, the task ends.
1. The robot looks for the object.  
If the robot can find the target object, the robot should progress to grasp the object.  
If the robot cannot find the target object and judges that the object does not exist, the robot should send the **"Does_not_exist"** message to the avatar.
    1. If the indication is correct, a score is added and the avatar sends **"Corrected_instruction"** message to the robot.   
The robot then should look for the new object.  
    1. If the indication is not correct, the task will end.
1. The robot grasps the object.
1. The robot sends the **"Object_grasped"** message to the avatar.
1. The avatar checks whether the grasped object is correct.  
If it is successful, a score is added.  
If it is unsuccessful, the task ends and the session moves on to the next one.
1. The robot carries out the instruction after grasping.
1. The robot sends the **"Task_finished"** message to the avatar.
1. The avatar checks the achievement condition of the target behavior.   
If it is successful, a score is added and the session goes to the next.


- If the task ends (successfully or unsuccessfully): 
The avatar sends a **"Task_succeeded"** (successful task) or **"Task_failed"** (unsuccessful task) message to the robot to start the next task when participants still have attempts left.  
The avatar sends the **"Mission_complete"** message to the robot to end the competitive challenge when participants have no attempts left.
- If the time limit has passed:  
The avatar sends the **"Task_failed"** message to the robot to indicate the task was unsuccessful.
- The robot can send **"Give_up"** message if it is impossible to achieve the task. In that case, the task is aborted, the **"Task_failed"** message is sent, and the session moves on to the next one.


# Notes

## Destination of Grasped Objects

Basically please put the grasped object on a desk or the like.  
However, if the destination is a person, move the arm so that the center of the grasped object is
within the sphere of the following image.

![destinationSphere](https://github.com/RoboCupatHomeSim/handyman-unity2/wiki/images/destination-sphere-of-human-avatar.jpg)
