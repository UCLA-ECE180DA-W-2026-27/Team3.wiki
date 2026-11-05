## # 1. Introduction

Automated and autonomous systems have become a prominent area of technological innovation in recent years. From warehouse inventory robots that navigate around shelves and workers to autonomous spacecraft that use sensors to dock, these systems can reduce human workload, increase efficiency, and potentially improve safety by reducing human error. Beyond their technological advances, autonomous systems also have far-reaching effects on society. Legislation surrounding autonomous vehicles and the regulation of humanoid robots are just two examples of the societal questions these technologies raise.

One particularly recognizable application of these systems is automated vehicles. Companies such as Tesla and Waymo have invested heavily in advanced driver-assistance systems (ADAS) and automated driving systems (ADS), bringing varying levels of vehicle automation into everyday life. Although both companies are pursuing the broader goal of driverless transportation, their systems differ in their levels of autonomy and how they understand the external environment. 

The second difference centers on robotic perception, or how robots use sensor data to understand their surrounding world. Before making decisions on their movement, robots need to establish what objects are present and where they are. For example, an autonomous vehicle must distinguish a curb from a lane boundary and a pedestrian on the sidewalk from one in their direct path. Sensors collect measurements that perceptions systems process in order to make these distinctions, which are then used to make intelligent driving decisions. Tesla’s camera-based Tesla Vision approach and Waymo’s multi-sensor combination of cameras, LiDAR (Light Detection and Ranging), and radar illustrate different approaches to collecting informative data. This article will explain how LiDAR and camera-based perception work, why certain systems combine them, and compare their strengths and limitations. Radar and sonar will also be discussed to provide additional context. 



## # 2. Context: LiDAR, radar, and sonar

LiDAR, radar, and active sonar allow autonomous systems to detect and track objects in their surroundings. Each of the three technologies emits waves of energy and analyzes the returning echoes to detect objects and estimate their distances. Radar commonly uses microwaves, sonar uses sound waves, and LiDAR uses laser light, typically near infrared. LiDAR and radar signals both travel at approximately 300 million meters per second in air while sound travels at around 343 meters per second. Their echoes therefore return much faster than sound waves, although overall measurement speed also relies on sensor design and processing. 

Additionally, infrared light has a much shorter wavelength than microwaves, resulting in narrower beams for a given aperture size as shown by Figure 1. A narrower beam illuminates a smaller and more targeted region, potentially helping distinguish nearby objects. For example, a narrower beam could distinguish two chair legs that a broader beam might illuminate together. This supports fine angular resolution, although true performance depends on the optics of the receiver as well. The following section outlines how LiDAR measures distance and builds a spatial representation of its surroundings.



The figure above illustrates how a smaller wavelength corresponds to less diffraction spreading for a fixed aperture size. Single-slit diffraction provides a simplified illustration of this relationship, but it’s important to note that LiDAR optics and radar antennas have different geometries. 

To find the first dark minimum, consider light coming from two points within the slit that are separated by a distance d/2 (half the width of the slit). For a distant observation point, the light paths can be approximated as parallel. At an angle θ above the horizontal, the path difference between the two rays is d/2sinθ. When this path difference equals half a wavelength, the waves arrive out of phase and cancel out, resulting in destructive interference:
d/2sinθ = 𝛌/2
dsinθ = 𝛌

Every point in the upper half of the slit has a corresponding lower point that is d/2 below it. These contributions cancel in pairs across the slit, creating the first dark minimum.

Since slit width (aperture size) is held constant, a smaller wavelength means a smaller θ, narrowing the central bright region. Overall, this shows how LiDAR’s shorter wavelengths result in narrower beams in radar for a constant aperture size, supporting finer angular resolution. 


## # 3. How LiDAR works

Pulsed time-of-flight LiDAR measures distance by emitting pulses of laser light (near-infrared), and detecting their reflections from surrounding surfaces. The LiDAR receiver collects the returning light and directs it onto a photodetector, which converts the photons into an electrical signal. Timing electronics and processing then determine the delay between emission and detection, commonly referred to as the light’s time-of-flight. Using the speed of light in air (c = 3 x 10^8 meters per second), the distance to the reflected surface is calculated as d = cΔt/2. In this equation, Δt represents the pulse’s round trip travel time. We divide by 2 to convert the total distance traveled into the one-way distance between the sensor and object.

Scanning LiDAR then repeats this process in different directions to calculate the distance to billions of points. Combining each distance with the corresponding beam direction produces spatial coordinates. A 2D LiDAR samples points within a plane while 3D LiDAR includes points in both horizontal and vertical directions. LiDAR then uses these points to form a point cloud to represent the sampled surfaces in the surrounding scene. Many LiDAR systems also output the intensity to describe the strength of the reflected signal. It’s important to note that the point cloud solely describes the surrounding geometry. In order to identify a cluster as a person, vehicle, or building, the point cloud must be processed further by geometric and machine learning models. 

Different LiDAR systems scan the field of view in different ways. Mechanical spinning mechanisms typically use bulky rotating mirrors to sweep the beams. Other designs lack moving parts and are steered by micro-mirrors or electronically, resulting in their preference by the automotive industry. These approaches represent tradeoffs in field of view, cost, size, etc. 

## # 4. How camera-based perception works


## # 5. Citations	
https://www.ibm.com/think/topics/lidar

https://shadow.merl.com/publications/docs/TR2023-089.pdf

https://arxiv.org/html/2004.08467v1

[https://dev.realsenseai.com/news-insights/d400/beginners-guide-to-depth/](https://dev.realsenseai.com/news-insights/d400/beginners-guide-to-depth/?utm_source=chatgpt.com)

https://docs.opencv.org/4.13.0/dd/d53/tutorial_py_depthmap.html?utm_source=chatgpt.com