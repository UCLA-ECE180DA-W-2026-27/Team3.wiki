## 1. Introduction
![alt](https://www.google.com/imgres?q=cyclist%20at%20junction&imgurl=https%3A%2F%2Fthumbs.dreamstime.com%2Fb%2Fcyclist-stops-pushes-pedestrian-signal-button-intersection-back-view-bicyclists-use-ped-road-sign-flat-vector-341677028.jpg&imgrefurl=https%3A%2F%2Fwww.dreamstime.com%2Fillustration%2Fjunction-cyclist.html&docid=eSNWTsEXPIbT_M&tbnid=9R6Aa4iwoKRcYM&vet=12ahUKEwjzmsOi-suYAxUYfzIDHTN8LjAQnPAOegUIngEQAA..i&w=800&h=589&hcb=2&itg=1&ved=2ahUKEwjzmsOi-suYAxUYfzIDHTN8LjAQnPAOegUIngEQAA)

Autonomous navigation refers to a robot being able to move around and reach a destination within an environment, avoiding any obstacles. This is a key challenge within robotics, with applications including warehouse robots, delivery systems, and autonomous vehicles.

A common approach to autonomous navigation includes using several modules such as perception, localisation, mapping, pathfinding, and motion control. Each can be used to identify obstacles, find the location of the robot, and create safe paths.

Recent advancements in deep learning and computer vision have been developed to provide a new approach to autonomous navigation. Rather than using individual modules, researchers are creating systems that can learn how to understand environments and navigate from video input. 

## 2. Computer Vision

Before a robot can navigate, it needs to understand what is happening around it. Computer vision is a field that aims to let machines _see_. The advances in computer vision have allowed much of the development in autonomous navigation.

### Object Detection and Semantic Segmentation
![Demo of SAM3 segmenting a video](https://github.com/facebookresearch/sam3/blob/main/assets/player.gif)

Object detection is the task of identifying objects in pictures, such as pedestrians and vehicles. Neural networks are used to locate these objects using bounding boxes and predict what they are.

Semantic segmentation is the task of classifying each pixel into a category. Within autonomous driving, this can be used to identify sections such as roads, pavements, and lane markings. This can indicate where the robot can drive. In recent years, models like Segment Anything Model(SAM) have high accuracy with large-scale training. SAM3 is a model that can segment based on text input such as object names and color.

However, knowing where an obstacle is not enough. The robot must know where it is, how far away the object is, and how it is moving.

### Depth Estimation

Depth is the distance from the camera sensor to the object surface.

Stereo vision is an old and reliable algorithm that compares features in two separate cameras to calculate depth. Monocular vision uses a single camera to calculate depth from geometric shapes or patterns. Depth estimation is a field currently being actively researched, while for navigation, multi-camera input is used more often to use stereo vision.

![Depth-Anything-V2 use example on 2D images](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSejBPS8hbpRm7O-ea38rhJ-BLdBGB3KlazwdN4Ijpbju_-VMF6ZnFjv1s&s=10)

Depth prediction from a 2D image is difficult. But modern models like Depth-Anything-V2 leverage vision transformers, a type of neural network architecture, to predict depth from a monocular image and have seen considerable success.

![BEVFormer demo](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTlHorVTlikVXyG_w8gvCvG2XE2ejItKxvDyRboKLimAA&s=10)

A major advancement has been the Bird's-Eye-View (BEV) representation. This takes data from the cameras and creates a top-down representation of the scene. BEVFormer used spatiotemporal transformers to create a 3D object detection and map segmentation system from multiple camera angles.

Planning requires knowing the location of objects in relation to the robot, and BEV representations are helpful to get an understanding of the environment and objects' positions relative to the robot.

## 3. Localization and Mapping

In addition to identifying obstacles the robot must also know where it is. Simultaneous Localization and Mapping (SLAM) lets a robot estimate its pose and construct a map of an unfamiliar environment.

Visual SLAM looks at a sequence of frames to identify and track features in the scene. This can allow the robot to identify different features in the environment. The changes between frames can help estimate the camera's movement, i.e., the robot itself.

ORB-SLAM3 is a classic algorithm released in 2020 that can be used with monocular, stereo, and RGB-D cameras. Optional inertial data from an IMU can also be included as an input to the algorithm. This allows the robot to map out the environment that it is in and use it as the input for navigation tasks.


## 4. Tesla and its Vision-Based Approach

There are largely two types of sensors being used for autonomous driving, each used by the two familiar companies, Waymo and Tesla. Waymo uses LiDAR (Light Detection and Ranging), which measures distances by firing laser pulses at a target and using the reflection time to measure the distance to an object. Tesla, on the other hand, uses vision. Tesla CEO Elon Musk is an advocate for vision-based navigation, reasoning that humans see with biological vision and neural networks, not lasers shooting out of their eyes. Tesla's Full Self-Driving feature has undergone rapid development, all starting from an AI star joining the company to lead the project.

Andrej Karpathy, the co-founding research scientist of OpenAI joined Tesla in 2017 as the Director of AI and Autopilot Vision until 2022. His main goal was to develop neural networks to understand complex environments using cameras and to make driving decisions.

During the Tesla AI Day in 2021 he showed a system that uses eight cameras around the vehicle.

![Tesla example](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSPgB2vppKE4Ht_zfyJ-Q-7fSqOcuc08PGiyyJQajdRzA&s=10)

Previous systems would use individual camera images for perception. However, this could cause issues when trying to identify objects and lane markings in separate images because of the lack of consistency in spatial representation.

Tesla proposed a solution to convert the camera features into a unified 3D representation known as vector space.

The system first identifies features from the 2D images and uses depth estimation using some camera overlap and neural networks. Then, the feature and depth information is used to predict voxels, a 3D equivalent of a pixel, to predict occupancy in 3D space.

The vector space constructs a BEV of roads, curbs, vehicles, traffic lights, object locations, and estimated velocities. Because the space is 4D, meaning it has temporal information, it can predict the motions of the surrounding objects to be able to maneuver through them.

This shows the shift in autonomous driving research from individual 2D images towards creating 3D representations of the world. Tesla also focused on using large scale training of their neural networks, following the recent trend of AI training.

## 5. Trajectory Generation

Once the robot understands the surroundings, it needs to decide how it should move.

Classical pathfinding algorithms such as A* and Rapidly-exploring Random Trees (RRT) can be used to find collision-free paths using maps.

These can create a path or waypoints. Further planning and control methods can be used to take into account velocity, acceleration, steering limitations, and moving obstacles.

Modern research has focused on end-to-end navigation. This means neural networks can be used to use visual input to produce planning decisions.

Rather than individual perception and planning systems, neural networks can create possible paths based on visual features and driving intentions.

The UniAD framework from 2023 showed planning-oriented autonomous driving. The perception and prediction components were optimised jointly to help vehicle planning.

![VADv2](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS8AenFce7oinvb4G5t-y1J73MdZU5JrDrb2RtBXRu9Ig&s=10)

More recently, VADv2 from 2026 has shown how probabilistic planning can be used. This means that the system can create a distribution of possible drives rather than just a single prediction. This helps account for uncertainty as multiple paths may be appropriate in a given moment.

This suggests that autonomous navigation is moving towards systems that can learn how to navigate within a learned environment.

## 6. Current Developments

Tesla has developed their Full Self-Driving (FSD) (Supervised) system. This can navigate junctions, change lanes, and react to vehicles around it. However, it still requires a driver paying attention to the system. It is not a fully autonomous system yet.

Tesla has also tried to develop driverless robotaxi systems. However, this should not be confused with FSD (Supervised) because of its limitations in the service area. It is in service in California, Florida, and Texas.

![waymo](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTDuH4fWR9pJa8TwUbE_ffo-EYzRAS9FvPtGHkeQVBIvQ&s=10)

Other companies have developed different systems using other sensing strategies. Waymo's sixth-generation autonomy uses cameras, LiDAR, and radar.

This highlights an area of research that is currently being explored. Can camera-based systems be reliable enough, or do they require further inputs?

## 7. Challenges

There are still challenges to overcome when using visual inputs for autonomous navigation.

Cameras can struggle in low-light conditions, glare, heavy rain, fog, and when the view is blocked. This limits the service time for Tesla's Robotaxi to stop at 2 AM, while LiDAR competitors like Waymo run 24/7. 

It is also a big question whether people are willing to trust a probabilistic model to perform safely at every turn and steer. The large safety risk of autonomous driving is also a reason why people are less likely to use the service than other AI products like LLMs.

Ultimately, autonomous navigation requires more than accurate image recognition. The navigation algorithm built on top of the perception system is more important to maneuver safely. But the attention towards neural networks for motion planning is a major direction for the development of not only cars, but all robots.