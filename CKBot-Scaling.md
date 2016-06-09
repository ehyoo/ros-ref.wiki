##Integrating two CKBots with MoveIt!
Scaling with the CKBots is hard.  
I'll try to detail how we got two bots to work with the guide the Jun wrote.  

##Step 1:  
The controller manager stays the same.
Change the `one_ckbot_controller.yaml` like so:
```
# 72
one_ckbot_position_controller:
    controller:
        package: dynamixel_controllers
        module: joint_position_controller
        type: JointPositionController
    joint_name: ubar_1
    joint_speed: 5.0
    motor:
        id: 72
        init: 1981
        min: 512
        max: 3450

# 8
two_ckbot_position_controller:
    controller:
        package: dynamixel_controllers
        module: joint_position_controller
        type: JointPositionController
    joint_name: ubar_2
    joint_speed: 5.0
    motor:
        id: 8
        init: 1981
        min: 512
        max: 3450

multi_ckbot_joint_trajectory_action_controller:
    controller:
        package: dynamixel_controllers
        module: joint_trajectory_action_controller
        type: JointTrajectoryActionController
    joint_trajectory_action_node:
        min_velocity: 0.25
        constraints:
            goal_time: 1.0
```
Note the addition of a second `position_controller`, and that the (now renamed) `trajectory_action_controller` is unchanged. 

```
<launch>
  <rosparam file="$(find ckbot_controllers)/two_ckbot_controller.yaml" command="load"/>
  <node name="multi_controller_spawner" pkg="dynamixel_controllers" type="controller_spawner.py"
        args="--manager=ckbot_manager
              --port port_0
              --type=simple
              one_ckbot_position_controller
              two_ckbot_position_controller"
        output="screen"/>

  <node name="one_ckbot_action_controller_spawner" pkg="dynamixel_controllers" type="controller_spawner.py"
        args="--manager=ckbot_manager
              --type=meta
              multi_ckbot_joint_trajectory_action_controller
              one_ckbot_position_controller
              two_ckbot_position_controller"
        output="screen"/>
</launch>
```
Note the 

