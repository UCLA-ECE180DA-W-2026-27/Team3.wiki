## Introduction: What Is Facial Recognition?

Facial recognition is a software system that can detect and recognize a person’s face from an image or video. It is a fast way to provide software verification based on a person’s face. Today, facial recognition is ubiquitously used around the world. Millions of iPhones in the world require face recognition when powered on to allow its owner to log in. In high-security buildings like airports, national borders, and government buildings, facial recognition is used to make identity verification as fast as possible while maintaining a high level of accuracy. Given the widespread use of facial recognition in the modern world, it’s important to understand how the technology works so we can use it effectively in our projects.

<img width="678" height="452" alt="images" src="https://github.com/user-attachments/assets/56be86e1-c98d-44ca-9d21-95fcfaa71af2" />

## Stage 1: Image Acquisition

To recognize a face, the system must first have an image to look for the face. This image could come from a camera or a video feed. High-resolution images are more likely to produce accurate facial detection and recognition; if there is not enough resolution, the software might not be able to correctly interpret the facial features to identify the face. In addition, facial recognition software works the best when the face in the image is easy to see and recognize; this means that the optimal image has good lighting and angles to best show the face, and that the person is not wearing occlusive clothing like masks, sunglasses, or hats.

## Stage 2: Face Detection

Once the image is processed, the system must first locate the face in the image before it can identify who the person is. The goal is to output a bounding box (a tight rectangle that captures the edges of the object) around each detected face in the image. Each bounding box is represented by x and y coordinates (usually the top left corner) and the width and height of the box, measured in pixels. With the bounding box method, multiple faces can be detected within one image.

	Modern face detection systems often use convolutional neural network (CNN) detectors. These detectors use a large training set of images to learn visual patterns that make up a face. Then with the input image, the CNN convolves multiple layers across the image to identify basic patterns such as edges and textures, then more meaningful structures from these such as facial features.

<img width="450" height="295" alt="images-1" src="https://github.com/user-attachments/assets/64a658ac-f8c2-446b-ab71-e3cffad35012" />

## Stage 3: Face Alignment


	Within the bounding box, the face might not be positioned towards the camera, making facial recognition difficult. We have to preprocess the image to rotate the face towards the camera and crop the image as necessary, so that the facial proportions are consistent to what we expect.
	This is because facial recognition algorithms detect certain facial landmarks, such as the corners of eyes, the tip of the nose, and the corners of the mouth. To recognize one face from another, the algorithm compares the distance between these features. So we want to reduce the impact of differences in setting between photos of the same person, so that the same features appear in consistent locations across different images.


## Stage 4: Feature Extraction

Now given the normalized face, the software processes the face to extract numerical features. This is usually done through a deep learning model, which takes the normalized face as input and outputs a face embedding: a vector of numbers that represent the face through data such as the distances between facial landmarks, or the characteristics of the features themselves. The underlying idea is that images of the same person should produce very similar face embeddings.

<img width="700" height="367" alt="1_WztM6W9NJYGeJI2FFtMA1g" src="https://github.com/user-attachments/assets/39792725-a128-4061-948c-63913398c057" />

## Stage 5: Face Identification

The face embedding from the image is now compared against a database of stored embeddings to look for a match. A metric such as cosine similarity, which measures how similar two vectors are, is calculated between the face embedding of the current image, and of the expected person’s face embedding in the database. If the similarity exceeds a set threshold, the system could consider the two faces to be a match.

<img width="511" height="128" alt="cosine-similarity-formula-equivalent" src="https://github.com/user-attachments/assets/0c8d3af2-a35b-46a9-beb5-2440deb397a8" />

## Limitations of Facial Recognition

Facial recognition is a useful tool in our daily lives for speeding up identity verification, but also comes with drawbacks that must be considered when choosing to use it in a security system.
	The first consideration is the false positive and false negative rate. A false positive is when a system incorrectly accepts two different people as the same person; a false negative is when a system incorrectly thinks two pictures of the same person are of two different people. The rate of these errors depends on the similarity threshold required to accept two images as the same person. A high threshold makes the system stricter, reducing false positives, but can also increase false negatives which might inconvenience users who should be authorized to enter. A low threshold makes the system more permissive, reducing false negatives, but can also potentially allow false acceptances of people who are not authorized to be in the area.
	Another consideration is an inherent bias in facial recognition software. The National Institute of Standards and Technology (NIST) found in their 2019 report, Face Recognition Vendor TEST (FRVT) Part 3: Demographic Effects, that false positives are more common in women than men, in children than adults, and in African and East Asian populations than white populations. These trends are likely due to skewed demographics in the model’s training data, and is a limitation that engineers should keep in mind when using facial recognition tools.
	Finally, people have raised privacy and security concerns with sharing their facial data. Registering in a facial recognition system is often done unknowingly to the subject, and the system may retain this data for a long time and use it for other purposes. On a large scale, facial recognition can be used to monitor people’s activities without their knowledge, revealing sensitive details about their lives. To reduce this risk, engineers should communicate when biometric data is being collected, and should obtain consent and only use the data for the application’s intended purpose.


