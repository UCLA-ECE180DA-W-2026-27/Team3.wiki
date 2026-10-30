## 1. Introduction

Autonomous navigation refers to a robot being able to move around and reach a destination within an environment, avoiding any obstacles. This is a key challenge within robotics, with applications including warehouse robots, delivery systems, and autonomous vehicles.

A common approach to autonomous navigation includes using several modules such as perception, localisation, mapping, pathfinding, and motion control. Each can be used to identify obstacles, find the location of the robot, and create safe paths.

Recent advancements in deep learning and computer vision have been developed to provide a new approach to autonomous navigation. Rather than using individual modules, researchers are creating systems that can learn how to understand environments and navigate from video input. 

## 2. Computer Vision

Before a robot can navigate, it needs to understand what is happening around it. Computer vision is a field that aims to let machines _see_. The advances in computer vision have allowed much of the development in autonomous navigation.

### Object Detection and Semantic Segmentation

Object detection is the task of identifying objects from pictures, such as pedestrians and vehicles. Neural networks are used to locate these objects using bounding boxes and predict what they are.

Semantic segmentation is the task of classifying each pixel into a category. Within autonomous driving, this can be used to identify sections such as roads, pavements, and lane markings. This can indicate where the robot can drive.

However, knowing where an obstacle is not enough. The robot must know where it is, how far away the object is, and how it is moving.

### Depth Estimation

Depth is the distance from the camera sensor to the object surface.

Stereo vision is an old and reliable algorithm that compares features in two separate cameras to calculate depth. Monocular vision uses a single camera to calculate depth from geometric shapes or patterns. Depth estimation is a field currently being actively researched, while for navigation, multi-camera input is used more often to use stereo vision.

Depth prediction from a 2D image is difficult. Modern models like Depth-Anything-V2 leverage vision transformers, a type of neural network architecture, to predict depth from a monocular image.

A major advancement has been the Bird's-Eye-View (BEV) representation. This takes data from the cameras and creates a top-down representation of the scene. BEVFormer used spatiotemporal transformers to create a 3D object detection and map segmentation system from multiple camera angles.

Planning requires knowing the location of objects in relation to the robot, and BEV representations are helpful to get an understanding of the environment and objects' positions relative to the robot.

## 3. Localization and Mapping

In addition to identifying obstacles the robot must also know where it is. Simultaneous Localization and Mapping (SLAM) lets a robot estimate its pose and construct a map of an unfamiliar environment.

Visual SLAM looks at a sequence of frames to identify and track features in the scene. This can allow the robot to identify different features in the environment. The changes between frames can help estimate the camera's movement, i.e., the robot itself.

ORB-SLAM3 is a classic algorithm released in 2020 that can be used with monocular, stereo, and RGB-D cameras. Optional inertial data from an IMU can also be included as an input to the algorithm. This allows the robot to map out the environment that it is in and use it as the input for navigation tasks.


## 4. Tesla and its Vision-Based Approach

There are largely two types of sensors being used for autonomous driving, each used by the two familiar companies, Waymo and Tesla. Waymo uses LiDAR (Light Detection and Ranging), which measures distances by firing laser pulses at a target and using the reflection time to measure the distance to an object. Tesla, on the other hand, uses vision. Tesla CEO Elon Musk is an advocate for vision-based navigation, reasoning that humans see with biological vision and neural networks, not lasers shooting out of their eyes. Tesla's Full Self-Driving feature has undergone rapid development, all starting from an AI star joining the company to lead the project.

Andrej Karpathy joined Tesla in 2017 as the Director of AI and Autopilot Vision until 2022. His main aim was to develop neural networks to understand complex environments using cameras and to make driving decisions.

During the Tesla AI Day in 2021 he showed a system that uses eight cameras around the vehicle.

Previously systems would look at individual camera images for perception. However this could cause issues when trying to identify objects and lane markings in isolation.

The proposed solution is to convert the features from the cameras into a unified 3D representation known as vector space.

This contains information about roads, kerbs, vehicles, traffic lights, object locations and estimated velocities. The system can combine the information from multiple cameras and previous video frames. This allows it to understand relationships between objects.

The system also uses temporal information. This means that the network can understand how objects are moving by looking at previous frames. This can help identify information about parts of the environment that are no longer visible.

This shows there has been a shift in research to move away from individual 2D images towards creating consistent 3D representations. Tesla also focused on using large amounts of data for training their neural networks. They focused on selecting relevant data and automatically labelling it. This can help improve the ability of the networks to identify rare scenarios that may occur on public roads.

## 5. Path Finding

Once the robot understands what is going on, it needs to decide how it should move.

Classical path finding algorithms such as A and Rapidly-exploring Random Trees (RRT) can be used to find a collision free path.

These can create a path or waypoints. Further planning and control methods can be used to take into account velocity, acceleration, turning constraints and moving obstacles.

Recent research has focused more on end-to-end navigation. This means neural networks can be used to make the visual input more directly related to the planning.

Rather than individual perception and planning systems, neural networks can create possible paths based on visual features and driving intentions.

A study from 2023 showed how planning can be used for autonomous driving. The perception and prediction components were optimised together to help with planning.

More recently a study from 2026 has shown how probabilistic planning can be used. This means that the system can create a distribution of possible drives rather than just a single prediction. This helps account for uncertainty as multiple paths may be appropriate.

This suggests that autonomous navigation is moving towards systems that can learn how to navigate.

## 6. Current Developments

Tesla have developed their Full Self-Driving (FSD) (Supervised) system. This can navigate junctions, change lanes and react to vehicles around them however it still requires a vigilant driver. This means it is not fully autonomous.

Tesla have also tried to develop driverless robotaxi systems. However this should not be confused with FSD (Supervised). In September 2026 the National Highway Traffic Safety Administration announced they will investigate Tesla's certification of their driverless Cybercab after deployment in Austin, Texas.

Other companies have developed different systems. Waymo's sixth generation autonomy uses cameras, LiDAR and radar.

This highlights an area of research that is currently being explored. Can camera based systems be reliable enough or do they require further inputs?

## 7. Challenges

There are still challenges to overcome when using visual inputs for autonomous navigation.

Cameras can struggle in low light conditions, glare, heavy rain, fog and if the view is blocked. Neural networks can also struggle if they encounter unknown objects and situations that are not well represented in their training data.

Systems can also perform well in simulations but not perform safely in real situations.

Future research will likely focus on creating systems that can understand 3D scenes, plan trajectories with uncertainty, have efficient neural networks and use large amounts of driving data. Autonomous navigation requires more than just accurate object identification. The robot must be able to use the visual data to create a reliable understanding of the environment and physically navigate safely. A major direction in intelligent robotics is integrating computer vision, deep learning and motion planning.