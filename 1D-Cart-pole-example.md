In this page, we present a very simple toy example; 1D cart pole problem for better understanding and easy-of-use RaisimGym. To do this tutorial, we assume that you already set up raisimGym as presented in [README](../../blob/master/README.md) and are able to run one of the examples. It is also worth mentioning that [RaiSim Manual](https://slides.com/jeminhwangbo/raisim-manual) introduces fundamental ideas of Raisim, very useful theoretical background and examples so that it is strongly recommended to have a look alongside with this page.

This tutorial introduces the following and if you are already familiar with any, feel free to skip.

- [1. adding a new Raisim environment](#1-adding-a-new-raisim-environment)
  * [1.1 specifying resource path](#11-specifying-resource-path)
  * [1.2 registering the new environment](#12-registering-the-new-environment)
  * [1.3 create Environment.hpp and copy visSetupCallback.hpp](#13-create-environmenthpp-and-copy-vissetupcallbackhpp)
- [2. creating cart pole URDF model and configuration file](#2-creating-cart-pole-urdf-model-and-configuration-file)
  * [2.1 1D Cart pole](#21-1d-cart-pole)
  * [2.2 Configuration file](#22-configuration-file)
- [3. Raisim Environment.hpp](#3-raisim-environmenthpp)
- [4. training using Raisim](#4-training-using-raisim)
- [5. testing the trained model](#5-testing-the-trained-model)


### 1. adding a new Raisim environment
#### 1.1 specifying resource path
go to `raisim_gym/env/env` and create a folder named `cartpole` and create `__init__.py` in the same path with the following content.
```python
import os
from _raisim_gym import *

__CARTPOLE_RESOURCE_DIRECTORY__ = os.path.dirname(os.path.realpath(__file__))+'/cartpole'
```
This specifies our new environment's resource directory that will be used by other modules later on.
#### 1.2 registering the new environment
open `raisim_gym/setup.py` using your favorite editor, and add the following lines (around 28-30):
```python
elif environment == 'cartpole':
        __ENVIRONMENT_PATH__ = os.path.dirname(os.path.realpath(__file__)) + "/raisim_gym/env/env/cartpole"
```
#### 1.3 create Environment.hpp and copy visSetupCallback.hpp
create a file named Environment.hpp in `raisim_gym/env/env/cartpole` and copy [visSetupCallback.hpp](../../blob/master/raisim_gym/env/env/laikago/visSetupCallback.hpp) file from another example (e.g., laikago) to the same folder (`raisim_gym/env/env/cartpole`). `Environment.hpp` file is now empty but we will fill it in [3. Raisim Environment.hpp](#3-raisim-environmenthpp)

### 2. creating cart pole URDF model and configuration file
go to `raisim_gym/env/env/cartpole` and create another folder named `cartpole` (confusion alert! we now have two cartpole folders). And create `cartpole.urdf` and `default_cfg.yaml` files under the folder we just created. So far your folder structure should look like
<p align="center">
[[imgs/cartpole/folder_structure.png | height=250px]]
</p>

#### 2.1 1D Cart pole
We will create 4 links; `world`, `sliderBar`, `slider`, and `rod` with 3 joints; `world_to_sliderBar`, `sliderBar_to_slider`, and `slider_to_rod`. The figure below illustrates details and you can easily find the corresponding entities.
<p align="center">
[[imgs/cartpole/urdf_explain.jpg | height = 450px ]]
</p>
Let's add 4 links in the cartpole.urdf file as follow;

```XML
<?xml version="1.0"?>
<robot name="Cartpole">
<link name="world">  </link>
  <link name="sliderBar">
    <visual>
      <geometry>
        <cylinder radius="0.05" length="40"/>
      </geometry>
      <origin xyz="0 0 0" rpy="0 1.5708 0"/>
    </visual>
    <inertial>
      <mass value="0"/>
      <inertia ixx="1.0" ixy="0.0" ixz="0.0" iyy="1.0" iyz="0.0" izz="1.0"/>
    </inertial>
  </link>

  <link name="slider">
    <inertial>
      <mass value="2"/>
      <inertia ixx="2.0" ixy="0.0" ixz="0.0" iyy="1.0" iyz="0.0" izz="2.0"/>
    </inertial>
    <visual>
      <geometry>
        <box size="0.3 0.3 0.2"/>
      </geometry>
      <origin xyz="0 0 0"/>
    </visual>
  </link>

  <link name="rod">
    <inertial>
      <origin xyz="0 0 0.5"/>
      <mass value="5"/>
      <inertia ixx="1.0" ixy="0.0" ixz="0.0" iyy="1.0" iyz="0.0" izz="1.0"/>
    </inertial>
    <visual>
      <geometry>
        <cylinder radius="0.04" length="0.8"/>
      </geometry>
      <origin rpy="0 0 0" xyz="0 0 0.5"/>
    </visual>
  </link>
```
This is a very simple URDF model and you can also find more complex example from [ROS URDF tutorial page](http://wiki.ros.org/urdf/Tutorials/Building%20a%20Visual%20Robot%20Model%20with%20URDF%20from%20Scratch). Note that it is important to **create the `world` link** with fixed joint for Raisim.

and append 3 joints as fixed, prismatic, and revolute type

```XML
<joint name="world_to_sliderBar" type="fixed">
    <axis xyz="0 0 0"/>
    <origin xyz="0.0 0.0 5.0"/>
    <parent link="world"/>
    <child link="sliderBar"/>
</joint>

<joint name="slider_bar_to_slider" type="prismatic">
    <axis xyz="1 0 0"/>
    <origin xyz="0.0 0.0 0.0"/>
    <parent link="sliderBar"/>
    <child link="slider"/>
    <limit effort="1000.0" lower="-15" upper="15" velocity="5"/>
</joint>

<joint name="slider_to_rod" type="revolute">
    <axis xyz="0 1 0"/>
    <parent link="slider"/>
    <child link="rod"/>
    <origin xyz="0.0 0.0 0"/>
    <limit effort="80" lower="-6.28" upper="6.28" velocity="15"/>
    <dynamics damping="0.0" friction="0.0"/>
</joint>
</robot>
```
We move `sliderBar` 5m above the floor for better visualization and define the prismatic joint between `sliderBar` and `slider` in order to only allow x-axis movement (the blue axis in the `world` link). Finally, the revolute joint defines the rod and the slider relationship; rotating along y-axis (the red axis) with the origin of the rod (i.e., x=0, y=0, z=0). For simplity and easy of training, collisions are not considered in this example.

#### 2.2 Configuration file
open `default_cfg.yaml` file and fill in with the following code. These are some control flags and hyperparameters for PPO2 training. We will re-visit this in [training section](#4-training-using-raisim).

```XML
seed: 1
record_video: yes

environment:
  num_envs: 100
  num_threads: 40
  simulation_dt: 0.0025
  control_dt: 0.01
  max_time: 4.0
  learning_rate: 1e-3
  nminibatches: 10
  noptepochs: 10
  total_timesteps: 10000000
  eval_every_n: 50

  forceRewardCoeff: -5e-7
```

### 3. Raisim Environment.hpp

### 4. training using Raisim

### 5. testing the trained model







0 policy update | 50 policy update  
:-----------------------------------:|:------------------------------------:
[[imgs/cartpole/0.gif]] | [[imgs/cartpole/50.gif]]

100 policy update   | 200 policy update  
:-----------------------------------:|:------------------------------------:
[[imgs/cartpole/100.gif]] | [[imgs/cartpole/200.gif]]


