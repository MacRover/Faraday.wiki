## Background

Gazebo simulator uses URDF format for the models. URDF is an XML format for representing a robot model. Some of the common components described in the XML files are joints, links, visual & collision components. Learn more from [here](http://wiki.ros.org/urdf). In the repo, you may notice some .xacro files. These are basically URDF files with some extra functionality gained by using a macro language called xacro. 

Here is an example code that defines the chassis link from xacro file that was originally used for the rover:
```  
<!-- Define the chassis link -->
<link name='chassis'>

	<!-- Add a collision component for the chassis, in this case its just a box. You can also use meshes as collision components -->
	<collision name='collision'>
	  <!-- Origin is the coordinates and orientation-->
	  <origin rpy="0 0 1.5707" xyz="-0.4 0 -0.1"/> 
	  <geometry>
		<box size="0.7 1.0 0.3"/>
	  </geometry>
	</collision>
	
	<!-- Add a visual component for the chassis. Note how a stl file is refered. This is the mesh you export from SolidWorks  -->
	<visual name='chassis_visual'>
	  <origin rpy="0 0 0" xyz="0 0 -0.04"/>
	  <geometry>
		<mesh filename="package://simulation/robot/chassis_with_wheels.stl"/>
	  </geometry>
	</visual>
	
	<!-- Inertial component is necessary to have proper physics for the object  -->
	<inertial>
	  <mass value="20.0"/>
	  <origin xyz="0 0 -0.1" rpy=" 0 0 1.5707"/>
	  <inertia
		  ixx="1.0" ixy="0" ixz="0"
		  iyy="1.0" iyz="0"
		  izz="0.5"
	  />
	</inertial>
</link>
```
Then you can have joints such as this one between the chassis and the wheel:
```
<joint type="continuous" name="left_wheel_hinge">
	<origin xyz="0.045 0.49 -0.41" rpy="0 1.5707 1.5707"/>
	<child link="left_wheel"/>
	<parent link="chassis"/>
	<axis xyz="0 0 1" rpy="0 0 0"/>
	<limit effort="100" velocity="100"/>
	<joint_properties damping="0.0" friction="0.0"/>
</joint>
```
More information on what properties to use for joints can be found [here](http://wiki.ros.org/urdf/XML/joint)

## SolidWorks to URDF plugin

Although you can manually create each links and joints, using the SW2URDF plugin does all that for that using the properties you describe in SW. First make sure you have SW and the plugin is installed from [here](http://wiki.ros.org/sw_urdf_exporter).

You can then access the exported from the tools tab > Export as URDF>

### 1. Add the links

When you open the exporter tool, you can see links on the sidebar. Give your link a name, such as `chassis` or `front_right_wheel`. Select all the components that should be part of your link in the assembly view(blue means its selected). For example if my link is the chassis, I would select all the components that should be part of the chassis link, this will be considered as one object. You can select screws, spacers, bolts, etc to be part of the link you are working with. The example below the chassis being selected as a link.

[[https://github.com/MacRover/Rover/blob/master/assets/images/chassis_selected.png]]


Then you can add child links to the link. The hierarchy is based of how you want the connections to be. For example, the right wheel will be the child of the right suspension, and the right suspension will be the child of the chassis. For example, this is the current hierarchy for the rover:

[[https://github.com/MacRover/Rover/blob/master/assets/images/SW_hierarchy.png]]


