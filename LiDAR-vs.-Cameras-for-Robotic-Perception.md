## 1. Introduction

Automated and autonomous systems have become a prominent area of technological innovation in recent years. From warehouse inventory robots that navigate around shelves and workers to autonomous spacecraft that use sensors to dock, these systems can reduce human workload, increase efficiency, and potentially improve safety by reducing human error.

Robotic perception describes how robots use sensor data to understand their surrounding world. Before making decisions on their movement, robots need to establish what objects are present and where they are. For example, an autonomous vehicle must distinguish a curb from a lane boundary and a pedestrian on the sidewalk from one in their direct path. Sensors collect measurements that perception systems process in order to make these distinctions, which are then used to make intelligent driving decisions. Tesla’s camera-based Tesla Vision approach and Waymo’s multi-sensor combination of cameras, LiDAR (Light Detection and Ranging), and radar illustrate different approaches to collecting informative data. This article will explain how LiDAR and camera-based perception work, why certain systems combine them, and compare their strengths and limitations [1].


## 2. Active Sensing and Angular Resolution

LiDAR, radar, and active sonar allow autonomous systems to detect and track objects in their surroundings. Each of the three technologies emits waves of energy and analyzes the returning echoes to detect objects and estimate their distances. Radar commonly uses microwaves (frequency of ~77 GHz in automotive radar), sonar uses sound waves, and LiDAR uses laser light, typically near infrared (wavelengths like 905 nm or 1550 nm in automotive systems). LiDAR and radar signals both travel at approximately 300 million meters per second in air while sound travels at around 343 meters per second. Their echoes therefore return much faster than sound waves, although overall measurement speed also relies on sensor design and processing [2], [3]. 

Additionally, infrared light has a much shorter wavelength than microwaves, resulting in narrower beams for a given aperture size as shown by **Figure 1**. A narrower beam illuminates a smaller and more targeted region, potentially helping distinguish nearby objects. For example, a narrower beam could distinguish two chair legs that a broader beam might illuminate together. Recognizing a chair’s separate legs in a scene can preserve its shape rather than representing it as one large obstacle. This supports fine angular resolution, although true performance depends on the optics of the receiver as well. The following section outlines how LiDAR measures distance and builds a spatial representation of its surroundings.

<img width="700" alt="Single-slit diffraction diagram" src="https://github.com/user-attachments/assets/04f43cc4-df16-42de-b7a3-e5c2e702fbca"/>

**Figure 1.** Single-slit diffraction showing how shorter wavelengths produce less angular spreading for a fixed aperture size. Diffraction principles described in [4].

**Figure 1** illustrates how a smaller wavelength corresponds to less diffraction spreading for a fixed aperture size. Single-slit diffraction provides a simplified illustration of this relationship, but it’s important to note that LiDAR optics and radar antennas have different geometries. 

To find the first dark minimum, consider light coming from two points within the slit that are separated by a distance d/2 (half the width of the slit). For a distant observation point, the light paths can be approximated as parallel. At an angle θ above the horizontal, the path difference between the two rays is d/2sinθ. When this path difference equals half a wavelength, the waves arrive out of phase and cancel out, resulting in destructive interference:

$$
(d/2)sinθ = 𝛌/2
$$

$$
dsinθ = 𝛌
$$

Every point in the upper half of the slit has a corresponding lower point that is d/2 below it. These contributions cancel in pairs across the slit, creating the first dark minimum.

Since slit width (aperture size) is held constant, a smaller wavelength means a smaller θ, narrowing the central bright region. Overall, this shows how LiDAR’s shorter wavelengths result in narrower beams than radar for a constant aperture size, supporting finer angular resolution. 


## 3. How LiDAR works

Pulsed time-of-flight LiDAR measures distance by emitting pulses of laser light (near-infrared), and detecting their reflections from surrounding surfaces. The LiDAR receiver collects the returning light and directs it onto a photodetector, which converts the photons into an electrical signal. Timing electronics and processing then determine the delay between emission and detection, commonly referred to as the light’s time-of-flight. Using the speed of light in air (c = 3 x 10^8 meters per second), the distance to the reflected surface is calculated as 

$$
d = cΔt/2
$$

In this equation, Δt represents the pulse’s round trip travel time. We divide by 2 to convert the total distance traveled into the one-way distance between the sensor and object as shown in **Figure 2**.

<img width="800" alt="lidar-glossary-1600x900" src="https://github.com/user-attachments/assets/dd92e2ef-3872-4bfc-8fd3-bb5c3a454d1f" />

**Figure 2.** Pulsed time-of-flight LiDAR calculates distance using the delay between an emitted laser pulse and its reflected light. Source: Keysight [5].

Scanning LiDAR then repeats this process in different directions to calculate the distance to many points, often hundreds of thousands to millions of points per second. Combining each distance with the corresponding beam direction produces spatial coordinates. A 2D LiDAR samples points within a plane while 3D LiDAR includes points in both horizontal and vertical directions. LiDAR then uses these points to form a point cloud to represent the sampled surfaces in the surrounding scene. Many LiDAR systems also output the intensity to describe the strength of the reflected signal. It’s important to note that the point cloud primarily describes the surrounding geometry. In order to identify a cluster as a person, vehicle, or building, the point cloud must be processed further by geometric methods or machine learning models. 

Different LiDAR systems scan the field of view in different ways. Mechanical spinning mechanisms typically use bulky rotating mirrors to sweep the beams. MEMS systems steer beams using moving micro-mirrors and are described as semi-solid-state. Fully solid-state designs avoid all moving parts and may steer light electronically or measure multiple directions simultaneously. These approaches represent tradeoffs in field of view, cost, size, etc [3]. 


## 4. How camera-based perception works

Camera-based perception uses images to extract information about the surrounding environment. An ordinary RGB camera operates by focusing light onto an image sensor that converts the light into electrical signals. The camera then processes these signals into an image in which each pixel contains red, green, and blue (RGB) values. These values are used to describe the color and brightness in the photo, and patterns across the photo can be used to infer texture and boundaries. Software and computer vision models analyze the visual information in these frames to detect objects and recognize signs. However, it’s important to note that an RGB image does not directly measure distance for each pixel, although software can infer depth from visual information.

The fundamental challenge in depth perception is that projecting a three-dimensional real world snapshot onto a two-dimensional image results in information loss. For example, a small nearby object and a larger distant object can appear similar in size. Figure 3 uses forced perspective to make it seem as if the fingers are large enough to pinch the Leaning Tower of Pisa. As human observers, we recognize that the tower is much larger than the fingers since we are familiar with object sizes and context clues. This illustrates why apparent size alone is not a great indicator of distance. Thus, computer vision systems need additional information like learned visual cues, multiple camera perspectives, etc.

<img width="800" alt="Forced perspective with the Leaning Tower of Pisa" src="https://github.com/user-attachments/assets/dcd46fff-395b-493e-a158-415cfa3e20b1" />

**Figure 3.** Forced perspective makes the fingers look big enough to pinch the Leaning Tower of Pisa. Photo: Dmarcy, Wikimedia Commons, CC BY-SA 3.0 [12].

Monocular depth estimation addresses this by using visual cues from a single camera frame to predict depth. Among these cues are perspective, texture, occlusion, and learned object sizes. These relationships between such image patterns and depth are learned by machine learning models during training. Models then apply those relationships to create depth maps for new images where depth is relative to the camera’s location or an estimated distance in physical units. Since these kinds of models rely on learned patterns, depth perception in unfamiliar scenes may be inaccurate [6].

Conversely, stereo vision estimates depth via geometry by adding a second camera viewpoint. Typically, the two camera perspectives are separated by a known distance called the baseline and capture overlapping views of their environment. Once calibration and image rectification is complete, models identify corresponding features in both frames and calculate their horizontal displacement in pixels, or disparity. Objects close to both cameras produce larger disparities while distant objects produce smaller disparities as shown in **Figure 4**. Depth is then calculated as

$$
z=fB/d 
$$

where f is focal length in pixels, B is the baseline, and d is the disparity. One tradeoff of this two camera method is that matching can be difficult on blank walls, repeated textures, or surfaces only seen by one camera. Furthermore, for a fixed disparity error, uncertainty in depth increases with distance. This is because distant objects produce smaller disparities, meaning the same pixel-matching error causes a larger error in their estimated depth [7].

<img width="800" height="543" alt="832cf8_a22ffbebd38646ad93f28f9ef4880423~mv2" src="https://github.com/user-attachments/assets/a6a02360-8751-4829-9b65-56fc8b48c4ce" />

**Figure 4.** When measuring stereo disparity, closer objects have a larger horizontal displacement between the two camera images than farther objects. Source: Vision & Learning Center [13].

Some stereo systems improve their depth estimations by projecting light onto their scene, an approach known as active stereo. The projected light adds texture to otherwise blank surfaces and thus makes it easier for the two cameras to identify matching points in their images. Stereo geometry is still used to calculate depth. Camera-based perception is therefore made possible by providing both visual information for recognizing objects and depth estimates for understanding the objects’ spatial relationships [8].


## 5. Tradeoffs and Limitations
	
### LiDAR
Unlike ordinary RGB cameras, LiDAR provides direct distance measurements and creates a geometry of the surroundings without inferring depth, potentially making it a more reliable sensor for distance. Furthermore, since LiDAR emits its own infrared light, it can generally operate much better in darkness than a standard camera. However, LiDAR doesn’t have the rich color and RGB values produced by cameras, resulting in less texture information. Surfaces that are far and reflect less light can also produce weaker results since the receiver has less input light to work with. Finally, weather conditions such as fog, rain, and snow can scatter and absorb the emitted laser light, hindering LiDAR measurements [9]. 

### Cameras
Compared with LiDAR, RGB cameras have the ability to capture color, texture, and boundaries, which are useful for recognizing people and reading signs. Furthermore, basic cameras typically cost significantly less than LiDAR systems. However, camera-based perception is susceptible to darkness, glare, and sudden lighting changes that can obscure captured details. Depth estimation is another limitation posed by camera-based perception since monocular and stereo systems must infer distance from visual cues and reliable image matches. Matching can be further complicated by blank walls, repeated textures, and surfaces that only one camera can see. Fortunately, methods like active stereo can be used to improve matching by introducing texture and patterns to images [1].

### Example
To show the differences between the systems, we’ll use the pedestrians shown in **Figures 5 and 6**. In the lower camera image in Figure 5, the pedestrian is hard to distinguish from their surroundings because of the poor lighting captured at night. However, the upper LiDAR point cloud shows the pedestrian’s shape much more clearly since LiDAR measures reflected laser light and doesn’t depend on the environment being illuminated. Point clouds like this are then processed by models to figure out what different point clusters could represent (such as the pedestrian shown). This shows LiDAR’s advantage in poor light scenarios.

<img width="800" alt="16e929d5ca96444824f1d0d638a97a4e9217f33a-1206x680" src="https://github.com/user-attachments/assets/0bb82582-bc88-47e1-aacf-1fed5fefa5a3" />

**Figure 5.** LiDAR point cloud on top and RGB camera image on the bottom of the same pedestrian at night shows the advantages of LiDAR. Source: Ouster [10].

On the other hand, **Figure 6** shows how camera-based systems can excel in more lit scenarios. The camera image on the right gives information on details like the pedestrian’s clothing, the traffic light’s color, etc. The LiDAR point cloud excels in creating the surrounding geometry but lacks similar visual details. The appearance details revealed by cameras are vital in distinguishing objects and recognizing visual signals, showing how LiDAR and cameras provide complementary information.

<img width="800" alt="LiDAR and camera views of a pedestrian in daylight" src="https://github.com/user-attachments/assets/af72e904-f0b3-4570-9cf2-425363ce9383" />

**Figure 6.** LiDAR point cloud on the left and RGB camera image on the right of the same pedestrian crossing a street shows how cameras can capture more visual details. Source: Avride [11].


## 6. Sensor Fusion and Conclusion

The complementary strengths of LiDAR and cameras make it evident why sensor fusion is a common approach taken in perception systems. Sensor fusion can combine LiDAR's accurate distance measurements with cameras’ color and texture information to produce more informed results. While combining these inputs can improve perception, it’s important to note that this requires calibration and synchronization and doesn’t eliminate edge case scenarios like adverse weather. Ultimately, choosing between LiDAR, cameras, or a combined approach depends on the task, environment, budget, and compute available [1].


## 7. References

[1] A. Pandharipande et al., “Sensing and machine learning for automotive perception: A review,” IEEE Sensors Journal, vol. 23, no. 11, pp. 11097–11115, 2023. [Online]. Available: [https://shadow.merl.com/publications/docs/TR2023-089.pdf](https://shadow.merl.com/publications/docs/TR2023-089.pdf?utm_source=chatgpt.com)

[2] IBM, “What is LiDAR?” [Online]. Available: [https://www.ibm.com/think/topics/lidar](https://www.ibm.com/think/topics/lidar?utm_source=chatgpt.com). Accessed: Dec. 11, 2026.

[3] Y. Li and J. Ibanez-Guzman, “LiDAR for autonomous driving: The principles, challenges, and trends for automotive LiDAR and perception systems,” 2020, arXiv:2004.08467. [Online]. Available: https://arxiv.org/abs/2004.08467

[4] OpenStax, “4.1 Single-slit diffraction,” University Physics Volume 3. [Online]. Available: [https://openstax.org/books/university-physics-volume-3/pages/4-1-single-slit-diffraction](https://openstax.org/books/university-physics-volume-3/pages/4-1-single-slit-diffraction?utm_source=chatgpt.com). Accessed: Dec. 11, 2026.

[5] Keysight Technologies, “What is LiDAR and how does it work?” [Online]. Available: [https://www.keysight.com/us/en/cmp/topics/optical-design-engineering-glossary/what-is-lidar.html](https://www.keysight.com/us/en/cmp/topics/optical-design-engineering-glossary/what-is-lidar.html?utm_source=chatgpt.com). Accessed: Dec. 11, 2026.

[6] L. Yang et al., “Depth Anything V2,” in Advances in Neural Information Processing Systems, 2024. [Online]. Available: [https://arxiv.org/abs/2406.09414](https://arxiv.org/abs/2406.09414?utm_source=chatgpt.com)

[7] OpenCV, “Depth map from stereo images,” OpenCV Documentation. [Online]. Available: https://docs.opencv.org/4.x/dd/d53/tutorial_py_depthmap.html. Accessed: Dec. 11, 2026.

[8] RealSense, “Depth from stereo,” librealsense Documentation. [Online]. Available: [https://github.com/realsenseai/librealsense/blob/master/doc/depth-from-stereo.md](https://github.com/realsenseai/librealsense/blob/master/doc/depth-from-stereo.md?utm_source=chatgpt.com). Accessed: Dec. 11, 2026.

[9] M. Bijelic et al., “Seeing through fog without seeing fog: Deep multimodal sensor fusion in unseen adverse weather,” in Proc. IEEE/CVF Conference on Computer Vision and Pattern Recognition, 2020. [Online]. Available: [https://arxiv.org/abs/1902.08913](https://arxiv.org/abs/1902.08913?utm_source=chatgpt.com)

[10] Ouster, “Beyond the close call: Solving near miss detection with 3D digital lidar.” [Online]. Available: [https://ouster.com/insights/blog/beyond-the-close-call-solving-near-miss-detection-with-3d-lidar](https://ouster.com/insights/blog/beyond-the-close-call-solving-near-miss-detection-with-3d-lidar?utm_source=chatgpt.com). Accessed: Dec. 11, 2026.

[11] Avride, “Delivery robot.” [Online]. Available: [https://www.avride.ai/robot](https://www.avride.ai/robot?utm_source=chatgpt.com). Accessed: Dec. 11, 2026.

[12] Dmarcy, “Leaning Tower of Pisa 2011.jpg,” Wikimedia Commons, May 15, 2011. [Online]. Available: https://commons.wikimedia.org/wiki/File:Leaning_Tower_of_Pisa_2011.jpg. License: CC BY-SA 3.0, https://creativecommons.org/licenses/by-sa/3.0/. Accessed: Dec. 11, 2026.

[13] Vision & Learning Center, “Understanding Depth Perception: What It Is, How It Develops, and the Impact of Vision Conditions,” binocular disparity illustration. [Online]. Available: https://www.visionlearncenter.com/post/understanding-depth-perception-what-it-is-how-it-develops-and-the-impact-of-vision-conditions. Image: https://static.wixstatic.com/media/832cf8_a22ffbebd38646ad93f28f9ef4880423~mv2.png. Accessed: Dec. 11, 2026.