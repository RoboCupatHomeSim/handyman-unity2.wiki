A list of the settings files is as follows:
1. SIGVerseConfig / Handyman / HandymanConfig.json
1. SIGVerseConfig / Handyman / EnvironmentInfoXX.json
1. SIGVerseConfig / Handyman / AvatarMotionsXX.dat
1. SIGVerseConfig / Handyman / HandymanScore.txt
1. SIGVerseConfig / Handyman / PlaybackXX.dat

For SIGVerse configuration files, please refer to the following page.  
https://github.com/RoboCupatHomeSim/common-unity2/wiki/SettingFiles


# HandymanConfig.json

HandymanConfig.json is a dedicated Handyman settings file.

<table>
<tr><th> No </th><th> Name </th><th> Type </th><th> Example </th><th> Description </th></tr>
<tr>
  <td> 1 </td><td> teamName </td><td> string </td><td> H@ndyman </td>
  <td> Team Name </td>
</tr>
<tr>
  <td> 2 </td><td> sessionTimeLimit </td><td> int </td><td> 600 </td>
  <td> Time limit of each session </td>
</tr>
<tr>
  <td> 3 </td><td> maxNumberOfTrials </td><td> int </td><td> 15 </td>
  <td> Maximum number of trials </td>
</tr>
<tr>
  <td> 4 </td><td> isScoreFileRead </td><td> bool </td><td> false </td>
  <td> Read HandymanScore.txt or not. <br>
  It is for recovery in case of some failure. <br>
  <strong>true:</strong> Resume from the score file. <br>
  <strong>false:</strong> Normal mode. </td>
</tr>
<tr>
  <td> 5 </td><td> isGraspableObjects<br>PositionRandom </td><td> bool </td><td> false </td>
  <td> <strong>true:</strong> The positions of graspable objects are decided randomly when executed. <br>
  And outputs EnvironmentInfoXX.json. <br>
  (Then you need to manually correct the task message in EnvironmentInfoXX.json properly.)<br>
  <strong>false:</strong> The positions of graspable objects are decided using EnvironmentInfoXX.json. <br>
  And doesn't output EnvironmentInfoXX.json. </td>
</tr>
<tr>
  <td> 6 </td><td> isAlwaysGoNext </td><td> bool </td><td> false </td>
  <td> It is for debugging. <br>
  <strong>true:</strong> Even if it failed, it goes to the next step. <br>
  <strong>false:</strong> Normal mode. </td>
</tr>
<tr>
  <td> 7 </td><td> playbackType </td><td> int </td><td> 1 </td>
  <td> Playback mode <br>
  <strong>1:</strong> Record motions of scene objects. <br>
  <strong>2:</strong> Play the recorded motions. This is debug mode.</td>
</tr>
<tr>
  <td> 8 </td><td> bgmVolume </td><td> float </td><td> 0.01 </td>
  <td> BGM Volume. (between 0 and 1)</td>
</tr>
<tr>
  <td> 9 </td><td> reduceLoadInDataGen </td><td> bool </td><td> true </td>
  <td> Reduce the load of the robot's sensor data or not when generating competition data. <br>
  (Generating competition data means setting isGraspableObjectsPositionRandom=true.) <br>
  This parameter is used to avoid a lot of robot sensor data flowing and slowing down the PC performance. <br>
  <strong>true:</strong> Reduce the robot's sensor data when generating competition data. <br>
  <strong>false:</strong> Same as always. </td>
</tr>
</table>


# EnvironmentInfoXX.json

EnvironmentInfoXX.json is a file recording information about relocatable objects output by the Handyman app.  
The names of objects to grasp as well as the position and orientation of the graspable objects and other information are saved in the JSON format.  
**XX** in the file name is the attempt number of the task. EnvironmentInfo01.json would be the name of the file for the first attempt of a task.  

If isGraspableObjectsPositionRandom is **true** in HandymanConfig.json, the position and orientation of graspable objects is determined randomly on execution and output as this file.  
(Then you need to manually correct the task message properly.)

If isGraspableObjectsPositionRandom is **false**, the existing EnvironmentInfoXX.json file is used to arrange graspable objects.

The items in the file are as follows.

|No | Item                  | Description  |
|:-:| --------------------- | ------------ |
| 1 | taskMessage           | Instruction message |
| 2 | correctedTaskMessage  | Corrected instruction to use when a mistake is pointed out |
| 3 | environmentName       | Environment name |
| 4 | isEnvironmentNameSent | Send the environment name or send "unknown" |
| 5 | graspingTargetName    | Target object name |
| 6 | destinationName       | Destination object name |
| 7 | graspablesPositions   | Position of the graspable objects |
| 8 | destinationsPositions | Position of the destinations |

# AvatarMotionsXX.dat

AvatarMotionsXX.dat is a file recording the time-series motion data of the human avatar output by the Handyman app.  
**XX** in the file name is the attempt number of the task. AvatarMotions01.dat would be the name of the file for the first attempt of a task.  


# HandymanScore.txt

HandymanScore.txt is a file recording the score output by the Handyman app.  
This file records the score for the first task on the first line and the score for the second task on the second line.

An example of HandymanScore.txt is as follows.

```
70
100
60
20
```

The HandymanScore.txt file is fundamentally output to record the score, but a file already including scores can be used to start the next competitive task if isScoreFileRead is **true** in HandymanConfig.json.


# PlaybackXX.dat

PlaybackXX.dat is the file recording the movement of objects during the competitive task output by the Handyman app.  
This is a time-series data file that primarily records the position and orientation of objects that can be moved (robot, graspable objects, non-kinematic objects, etc.).  
This file is used to replay and confirm the movements of the robot that have been recorded.

**XX** in the file name is the attempt number of the task. Playback01.dat would be the name of the file for the first attempt of a task.

This file is output if playbackType in HandymanConfig.json is **1**.

If playbackType is **2** in HandymanConfig.json, the app loads Playback**00**.dat to play back the robot and movement of the objects in the scene that have been recorded.  
Therefore, if you would like to replay attempt 12 of a task, rename Playback12.dat in which the information has been recorded as Playback00.dat to use that file for playback.
