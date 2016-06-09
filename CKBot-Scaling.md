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
This was renamed to `two_ckbot_controller.yaml`. Note the addition of a second `position_controller`, and that the (now renamed) `trajectory_action_controller` is unchanged.  
The next change comes with the `start_controller.launch` file, renamed to `two_start_controller.launch`.  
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
Note how with the addition of another CKBot that we simply append more arguments to the nodes.  
At this point, the node list should look like this:  
```
/diagnostics
/motor_states/port_0
/multi_ckbot_joint_trajectory_action_controller/command
/multi_ckbot_joint_trajectory_action_controller/follow_joint_trajectory/cancel
/multi_ckbot_joint_trajectory_action_controller/follow_joint_trajectory/feedback
/multi_ckbot_joint_trajectory_action_controller/follow_joint_trajectory/goal
/multi_ckbot_joint_trajectory_action_controller/follow_joint_trajectory/result
/multi_ckbot_joint_trajectory_action_controller/follow_joint_trajectory/status
/multi_ckbot_joint_trajectory_action_controller/state
/one_ckbot_position_controller/state
/one_ckbot_position_controller/state
/rosout
/rosout_agg
/two_ckbot_position_controller/command
/two_ckbot_position_controller/state
```
And you should be able to make the CKBots move by publishing to the `/one_ckbot_position_controller/state` or `/two_ckbot_position_controller/state` as per Jun's tutorial.  

##Step 2:  

