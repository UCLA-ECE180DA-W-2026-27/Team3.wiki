# How driving systems locate a cyclist with cameras, LiDAR, and radar

## Locating cyclists
![alt](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQBurPVALisUpYw1NdvXwSsWt755Jio_mk4EoEmZ-3SRvoZl1TRGYZ5FO0&s=10)*A cyclist crosses an intersection.*

Imagine a scenario: cyclist approaching a intersection from the right. The approaching cyclist can be recognized by a car via cameras, LiDAR and radar. The car needs to know how far away the cyclist is and where they are moving in order to plan the path through the intersection. 

The car wanting to turn, must then to predict when the cyclist will reach the strip of pavement both intend to use. The position estimate is the starting point of this compute process. As observations come in, the car needs to process whether the gap is opening or closing, and whether to go through that gap.

Table 1. What each sensor can measure as the cyclist approaches. This comparison is based on the sensor descriptions in [1], [2], and [3].

| Observation | Evidence supplied | Remaining inference |
|---|---|---|
| Camera image | Image position and appearance | Depth and physical dimensions given projection, context, or additional views |
| Pulsed LiDAR return | Range along a known beam direction | Which returns belong to the cyclist and how they move over time |
| Doppler radar return | Range and line-of-sight speed relative to the sensor | Motion across the line of sight and association with the cyclist |

To get an estimate of the motion of the cyclist, draw a line from a stationary radar sensor to the cyclist. If the cyclist rides exactly perpendicular to that line, their radial speed is zero at that instant, even as they cross the car’s path [5]. This is a critical error that may lead to dangerous path planning if the car assumes the cyclist is not on the path. This can be solved by using multiple sensors and the changes over time in combination to plan the car's path.

## Tesla’s camera example

Even once a cyclist moves out of sight of a vehicle’s front facing camera and reappears in a side facing camera, a car must continue to identify where the cyclist is heading. Different orientations of cameras lead to different pixel positions being recorded for identical locations on the road. For instance, a road stripe is represented by different pixels in each camera image. Andrej Karpathy presented a neural network approach at Tesla’s 2021 AI Day which merges information from several cameras and predicts information in a common coordinate frame [1]. Using this approach, the system can identify where a cyclist is (in meters) relative to the car regardless of which camera views them.

As mentioned above, to locate a cyclist (for example at the center pixel of the front wheel of a vehicle), the system continues to need to assess distance. Even if a camera is correctly calibrated, the hub of a wheel could be five or ten meters (along that line of sight) away and still sit at the same center pixel. Again, information about the real size of a wheel and its orientation relative to the camera provides further assistance in assessing distances.

![alt](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSCxGwHtW6toZcH3avGSneZSWiZ1gq1uZtX6ByOcnYHmA&s=10)*Visualization of triangulation using two images shooting one object.*

As noted above, dual cameras can assist in determining distance. When both cameras observe a common object (such as a wheel hub) at the same time, they provide two different lines-of-sight. An approximate location for that object can then be identified as where these lines intersect as shown in the image, which is a process known as triangulation [6]. Again, this demonstrates the additional information that can be obtained from analyzing images from more than one camera. As noted above, the Tesla neural network approach learns to merge information from multiple camera images [1].

With meter level position information identified, the system can analyze changes in position over time. Analyzing original pixels would combine information relating to both cyclist movement and variations in camera perspective. By analyzing meter level positions instead, the system can disregard variation in camera perspective. It can then compensate for any movement and rotation of the car between successive frames. Following such compensation, a fixed object such as a lamp post should remain static. If such an object appears to move with a cyclist then this may indicate that there was an issue with accurately determining both the car’s position and its orientation.

You may refer to the Tesla AI Day presentation, where the vision section starts at 48:44 [1].

## Waymo’s complementary measurements

A pulsed LiDAR measures the time light takes to return back to the sensor after being shot. For example, if the round trip takes 100 ns and light travels at 300,000,000 m/s, this means the pulse covers 30 m. Divide the distance in half because it is a round trip; the surface is 15 m away. Range and beam direction together locate the return in the sensor frame.

![alt](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQwE6q34gEJSL8YJ6viYKB9ux5SYHjHGGvOf3meTTMhdg&s=10
)*Map of the surrounding environment created using LiDAR sensors.*

That return could have come from the cyclist’s torso, a wheel or the car behind them. Several returns can give the system an outline of many points on the object, and the camera image can help it identify what the points belong to. Like in the image above, the car can use the outlines to construct a map of the surrounding environment. Waymo’s 2024 description of its sixth-generation Driver lists 13 cameras, four LiDAR units and six radar units [2]. 

The camera and LiDAR sensors also see the scene from slightly different positions on the car, which would introduce differences in their perception. Imagine a narrow gap between the bicycle frame and the cyclist’s arm. A laser beam can pass through the gap and return from a parked vehicle, causing error. From the camera's perspective, the rider’s shirt sleeve may cover the same part of the parked vehicle. A point projected onto the sleeve can therefore have a plausible image position and still belong to a surface farther away. Checking nearby points for a sudden change in range gives the system another clue about which surface may have produced the return.

Radars add a different piece of information at the intersection. Imagine the car is stationary and the cyclist rides at 4 m/s at an angle of 60 degrees to the radar beam. The magnitude of the velocity component along the beam is 4 × cos(60°), or 2 m/s. A second cyclist riding directly along the beam at 2 m/s could produce the same radial speed. Their paths across the intersection would be quite different even though the perceived speed is the same. Tracking the cyclist’s changing direction from the car over several observations helps resolve that ambiguity [5].

## Projecting LiDAR returns onto an images

To check the correspondence or LiDAR readings with the images, an engineer needs two calibrations. The first is where the LiDAR sits and how it is rotated relative to the camera. The second is the camera’s projection, including its focal length and principal point. A simple calculation can be used to verify both expected direction and distance for a mapped point. Assume that image lens distortion has been corrected. Using the horizontal pinhole camera model described in [6].

To match the return to a cyclist, check whether the projected pixel is within the outline of the cyclist and whether the depth coherent with nearby returns from the rider or bike. If there are weveral return candidates for the same pixel, the closest depth is likely the best candidate. A sudden jump in depth flags background returns that can land inside the object outline, preventing the ambiguity at the border.

## What the planner can use

At the intersection, the planner needs a track that puts the cyclist and the vehicle in the same space at the same time. Camera appearance helps identify the rider. LiDAR can constrain the range to a surface, and Doppler radar measures one component of relative motion. Each observation comes with its own uncertainty. For the turning car, a few points assigned to the parked car behind the rider can make the crossing look farther away. A late image can place the cyclist behind their actual position. Accounting for both effects helps the planner estimate when the two paths could meet.

## References

[1] Tesla, “Tesla AI Day 2021,” Aug. 19, 2021, Tesla Vision segment beginning at 48:44. [Presentation](https://www.youtube.com/watch?v=j0z4FweCy4M&t=2924s)

[2] Waymo, “Meet the 6th-generation Waymo Driver,” Aug. 2024. [Technical overview](https://waymo.com/blog/2024/08/meet-the-6th-generation-waymo-driver/)

[3] P. Sun et al., “Scalability in Perception for Autonomous Driving: Waymo Open Dataset,” in *Proc. IEEE/CVF CVPR*, 2020. [Paper](https://openaccess.thecvf.com/content_CVPR_2020/html/Sun_Scalability_in_Perception_for_Autonomous_Driving_Waymo_Open_Dataset_CVPR_2020_paper.html)

[4] National Oceanic and Atmospheric Administration, “Radar Images: Velocity,” *JetStream*. [Radial velocity explanation](https://www.noaa.gov/jetstream/velocity)

[5] OpenCV, “Camera Calibration and 3D Reconstruction,” *OpenCV Documentation*, pinhole camera model and triangulation. [Documentation](https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html)
