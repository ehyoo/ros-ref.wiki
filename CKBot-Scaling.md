##Integrating two CKBots with MoveIt!
Scaling with the CKBots is hard.  
I'll try to detail how we got two bots to work with the guide the Jun wrote.  

##Step 1:  
The Controller Manager looks like this:  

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

