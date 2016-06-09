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
At this point, the topic list should look like this:  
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
With changing the URDF, I simply duplicated the given URDF code and shifted it slightly and changed the colour of the connector.  
```
<?xml version="1.0"?>
<robot name="two_ckbot">
  <link name="base_link">
    <visual>
      <geometry>
        <box size="0.272 0.2634 0.0913"/>
      </geometry>
      <origin xyz="0.0 0.0 0.04565"/>
      <!--The z-coord is the half of the box height.-->
      <material name="white">
        <color rgba="1 1 1 1"/>
      </material>
    </visual>
    <collision>
      <geometry>
        <box size="0.272 0.2634 0.0913"/>
      </geometry>
      <origin xyz="0.0 0.0 0.04565"/>
      <!--The z-coord is the half of the box height.-->
    </collision>
  </link>

  <link name="connector_1">
    <visual>
      <geometry>
        <cylinder length="0.00588" radius="0.03"/>
      </geometry>
      <origin xyz="0.0 0.0 0.00294"/>
      <material name="red">
        <color rgba="0.8 0.0 0.0 1"/>
      </material>
    </visual>
    <collision>
      <geometry>
        <cylinder length="0.00588" radius="0.03"/>
      </geometry>
      <origin xyz="0.0 0.0 0.00294"/>
    </collision>
  </link>

  <joint name="base_to_connector_1" type="fixed">
    <parent link="base_link"/>
    <child link="connector_1"/>
    <origin xyz="0.1072 0.0 0.0913"/>
    <!--The z-coord is the height of the manipulator base.-->
  </joint>

  <link name="bar">
    <visual>
      <geometry>
        <cylinder length="0.0576" radius="0.02"/>
      </geometry>
      <origin xyz="0.0 0.0 0.0288"/>
      <material name="orange">
        <color rgba="0.8 0.4 0.0 1"/>
      </material>
    </visual>
    <collision>
      <geometry>
        <cylinder length="0.0576" radius="0.02"/>
      </geometry>
      <origin xyz="0.0 0.0 0.0288"/>
    </collision>
  </link>

  <joint name="connector_1_to_bar" type="fixed">
    <parent link="connector_1"/>
    <child link="bar"/>
    <origin xyz="0.0 0.0 0.00588"/>
    <!--The z-coord is the height of the connector.-->
  </joint>

  <link name="rotor">
    <visual>
      <geometry>
        <cylinder length="0.067" radius="0.0327"/>
      </geometry>
      <origin xyz="0.0 0.0 0.0" rpy="1.57079633 0.0 0.0"/>
      <material name="orange"/>
    </visual>
    <collision>
      <geometry>
        <cylinder length="0.067" radius="0.0327"/>
      </geometry>
      <origin xyz="0.0 0.0 0.0" rpy="1.57079633 0.0 0.0"/>
    </collision>
  </link>

  <joint name="ubar_1" type="revolute">
    <parent link="bar"/>
    <child link="rotor"/>
    <origin xyz="0.0 0.0 0.0576"/>
    <!--The z-coord is the height of mid_ub_btm.-->
    <axis xyz="0 1 0"/>
    <limit effort="1.0" lower="-1.5708" upper="1.5708" velocity="5.0"/>
  </joint>

  <link name="u_frame">
    <visual>
      <geometry>
        <cylinder length="0.01" radius="0.0327"/>
      </geometry>
      <origin xyz="0.0 0.0 0.005"/>
      <material name="orange"/>
    </visual>
    <collision>
      <geometry>
        <cylinder length="0.01" radius="0.0327"/>
      </geometry>
      <origin xyz="0.0 0.0 0.005"/>
    </collision>
  </link>

  <joint name="rotor_to_u_frame" type="fixed">
    <parent link="rotor"/>
    <child link="u_frame"/>
    <origin xyz="0.0 0.0 0.035"/>
  </joint>

  <!-- Second ckbot -->
  <link name="connector_2">
    <visual>
      <geometry>
        <cylinder length="0.00588" radius="0.03"/>
      </geometry>
      <origin xyz="0.0 0.0 0.00294"/>
      <material name="blue">
        <color rgba="0.0 0.0 0.8 1"/>
      </material>
    </visual>
    <collision>
      <geometry>
        <cylinder length="0.00588" radius="0.03"/>
      </geometry>
      <origin xyz="0.0 0.0 0.00294"/>
    </collision>
  </link>

  <joint name="base_to_connector_2" type="fixed">
    <parent link="base_link"/>
    <child link="connector_2"/>
    <origin xyz="0.1072 0.1 0.0913"/>
    <!--The z-coord is the height of the manipulator base.-->
  </joint>

  <link name="bar_2">
    <visual>
      <geometry>
        <cylinder length="0.0576" radius="0.02"/>
      </geometry>
      <origin xyz="0.0 0.0 0.0288"/>
      <material name="orange">
        <color rgba="0.8 0.4 0.0 1"/>
      </material>
    </visual>
    <collision>
      <geometry>
        <cylinder length="0.0576" radius="0.02"/>
      </geometry>
      <origin xyz="0.0 0.0 0.0288"/>
    </collision>
  </link>

  <joint name="connector_2_to_bar_2" type="fixed">
    <parent link="connector_2"/>
    <child link="bar_2"/>
    <origin xyz="0.0 0.0 0.00588"/>
    <!--The z-coord is the height of the connector.-->
  </joint>

  <link name="rotor_2">
    <visual>
      <geometry>
        <cylinder length="0.067" radius="0.0327"/>
      </geometry>
      <origin xyz="0.0 0.0 0.0" rpy="1.57079633 0.0 0.0"/>
      <material name="orange"/>
    </visual>
    <collision>
      <geometry>
        <cylinder length="0.067" radius="0.0327"/>
      </geometry>
      <origin xyz="0.0 0.0 0.0" rpy="1.57079633 0.0 0.0"/>
    </collision>
  </link>

  <joint name="ubar_2" type="revolute">
    <parent link="bar_2"/>
    <child link="rotor_2"/>
    <origin xyz="0.0 0.0 0.0576"/>
    <!--The z-coord is the height of mid_ub_btm.-->
    <axis xyz="0 1 0"/>
    <limit effort="1.0" lower="-1.5708" upper="1.5708" velocity="5.0"/>
  </joint>

  <link name="u_frame_2">
    <visual>
      <geometry>
        <cylinder length="0.01" radius="0.0327"/>
      </geometry>
      <origin xyz="0.0 0.0 0.005"/>
      <material name="orange"/>
    </visual>
    <collision>
      <geometry>
        <cylinder length="0.01" radius="0.0327"/>
      </geometry>
      <origin xyz="0.0 0.0 0.005"/>
    </collision>
  </link>

  <joint name="rotor_2_to_u_frame_2" type="fixed">
    <parent link="rotor_2"/>
    <child link="u_frame_2"/>
    <origin xyz="0.0 0.0 0.035"/>
  </joint>
</robot>
```
Note the name changes with the duplicated CKBot.  
Setup with MoveIt!'s GUI should be straightforward- just be sure to take into consideration the second planning group for the second CKBot. 

##Step 3:  
Now navigate to the launch directory in the newly created package by the MoveIt! setup. In the directory, edit `two_ckbot_moveit_controller_manager.launch.xml` like so:  
```
<launch>
  <arg name="moveit_controller_manager" default="moveit_simple_controller_manager/MoveItSimpleControllerManager" />
  <param name="moveit_controller_manager" value="$(arg moveit_controller_manager)"/>
  <rosparam file="$(find two_ckbot_moveit_config)/config/controllers.yaml"/>
</launch>
```
This should be more or less identical bar the changes in the package names.  
Moving onwards to the `move_group.launch` file:  
```
<include file="$(find two_ckbot_moveit_config)/launch/planning_context.launch">
  <arg name="load_robot_description" value="true"/>
</include>
```
Once again, identical bar the names.  
In the `controllers.yaml` file you create in the `config` directory:  
```
controller_list:
 - name: multi_ckbot_joint_trajectory_action_controller
   action_ns: follow_joint_trajectory
   type: FollowJointTrajectory
   default: true
   joints:
     - ubar_1
     - ubar_2

```
Identical bar the addition of `ubar_2` in the list.  
Now we have to adjust the `joint_state_publisher` to subscribe to the second topic. 
Keep the file the same, file name and all, and adjust the subscriber line to match the following:

```
rospy.Subscriber('/one_ckbot_position_controller/state', JointStateDynamixel, self.controller_state_handler)
rospy.Subscriber('/two_ckbot_position_controller/state', JointStateDynamixel, self.controller_state_handler)
```
And this is where we are.  
RViz recognizes the CKBots but it doesn't respond to the planning seen in MoveIt!.
 




