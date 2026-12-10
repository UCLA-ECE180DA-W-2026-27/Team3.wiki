## Introduction: What Is Facial Recognition?

Facial recognition is a technology that uses computer vision and machine learning to identify or verify a person based on their facial features. It is increasingly used in everyday applications, including smartphone authentication, airport security, law enforcement, and access control systems. Although facial recognition can make identity verification faster and more convenient, its widespread adoption has raised important ethical questions regarding privacy, surveillance, accuracy, and demographic bias.

Understanding how facial recognition works is important not only for engineers developing these systems, but also for individuals concerned about the ethical implications of the technology. For example, an inaccurate recognition system could incorrectly identify an innocent person, while a system that collects facial data without consent could compromise individual privacy. Furthermore, different technical approaches to facial recognition can have different implications for accuracy, accessibility, and privacy. This article examines the five main stages of a facial recognition system, explaining the technologies involved and the advantages and limitations of each. By understanding these processes, we can better evaluate when facial recognition is appropriate and what safeguards should accompany its use.

<img width="678" height="452" alt="images" src="https://github.com/user-attachments/assets/56be86e1-c98d-44ca-9d21-95fcfaa71af2" />

_The image acquisition stage collects facial information using visual sensors such as RGB cameras, infrared cameras, or depth sensors. Different sensors provide different types of information, which can affect recognition performance under varying lighting and environmental conditions._

## Stage 1: Image Acquisition

The first stage of facial recognition is image acquisition, in which the system collects visual information containing a person's face. This information can come from a conventional RGB camera, a video feed, infrared (IR) sensors, or depth sensors. The type of sensor used depends on the application and the environmental conditions in which the system operates.

A conventional RGB camera captures images using red, green, and blue color channels. These cameras are widely used because they are relatively inexpensive and capture detailed visual information, including skin texture, facial features, and other characteristics. However, their performance can be affected by poor lighting, shadows, and changes in the environment. For example, a camera in a poorly lit building may capture an image with insufficient detail to recognize someone's facial features.

Infrared cameras offer an alternative because they capture infrared light rather than relying exclusively on visible light. Near-infrared (NIR) cameras can be used in low-light environments, making them useful for applications such as smartphone authentication. Some systems also use structured infrared light to capture additional information about the face. However, infrared imaging requires specialized hardware and can still be affected by environmental conditions and differences in how materials reflect infrared light.

Depth sensors provide another source of information by measuring the distance between the camera and different points on a person's face. This creates a three-dimensional representation of facial geometry rather than a conventional two-dimensional image. Depth information can help distinguish a real face from a photograph or flat image and can improve recognition under certain changes in pose and lighting. However, depth sensors are generally more expensive and may have limitations in outdoor environments or at longer distances.

Regardless of the sensor used, image quality is important. Resolution refers to the number of pixels in an image, typically expressed as width × height. Higher resolution can preserve more facial detail, but it does not automatically guarantee better recognition. The actual number of pixels covering the face matters more than the overall resolution of the image. A high-resolution image containing a very small face may still provide insufficient information for accurate recognition. Lighting, camera angle, motion blur, and facial obstructions such as masks or sunglasses can also affect the quality of the captured image.

**Ethical considerations**: Image acquisition is the first point at which privacy concerns arise. Cameras in public spaces can collect facial information from individuals who may not know they are being recorded. Engineers should consider whether collecting facial information is necessary for the application, whether individuals have been informed, and whether less invasive alternatives could accomplish the same purpose.

## Stage 2: Face Detection

Once an image has been acquired, the system must locate the faces within it. This process is called face detection. Unlike face recognition, which determines whose face is being observed, face detection only determines whether a face is present and where it is located.

Modern face detection systems commonly use convolutional neural networks (CNNs). A CNN is a type of deep learning model that processes images by applying filters across different regions of the image. Early layers identify relatively simple patterns, such as edges and textures, while deeper layers combine these patterns into more complex structures, such as eyes, noses, and other facial features.

The primary output of a face detector is a bounding box: a rectangle surrounding each detected face. The box is represented by its x and y coordinates, width, and height, typically measured in pixels. In addition to the bounding box, modern detectors generally output a confidence score, which indicates how strongly the model believes that the detected region contains a face. Many detectors also provide facial landmarks, such as the locations of the eyes and nose, which are used in the next stage of the recognition process.

Different detector architectures have been developed to improve detection accuracy and computational efficiency. For example, RetinaFace, introduced at CVPR 2020, detects faces while also predicting facial landmarks and three-dimensional facial information. This allows the system to obtain information useful for subsequent alignment without requiring an entirely separate detection process. Another approach, SCRFD, focuses on improving the balance between detection accuracy and computational cost. Its architecture redistributes computational resources throughout the network to improve the detection of faces, particularly smaller faces in images.

These improvements are important in practical applications. For example, an airport security camera may need to detect multiple faces in a crowded environment, including faces that occupy only a small portion of the image. A detector that performs well only on large, clearly visible faces would be less useful in this situation.

**Ethical considerations**: Detection errors can affect who is subsequently subjected to identification. For example, a detector that consistently fails to locate faces under certain lighting conditions may make the entire recognition system less reliable for some individuals. Engineers should evaluate detection performance across different environments, camera qualities, and demographic groups rather than assuming that one benchmark represents all real-world conditions.

<img width="450" height="295" alt="images-1" src="https://github.com/user-attachments/assets/64a658ac-f8c2-446b-ab71-e3cffad35012" />

_The detector identifies faces within an image and generates bounding boxes around them. It can also output confidence scores and facial landmarks, which help determine whether a detected region contains a face and provide reference points for the alignment stage._

## Stage 3: Face Alignment

After detecting a face, the system must prepare it for recognition. This process is called face alignment. The purpose of alignment is to standardize the position, orientation, and scale of a face so that the recognition model can compare facial features more consistently.

Even when two images show the same person, their faces may appear very different because of changes in camera angle, distance, and facial orientation. For example, one photograph might show a person looking directly at the camera, while another captures the same person with their head tilted slightly to the side. Without alignment, these differences can make it more difficult for the recognition model to identify the similarities between the two images.

Most modern facial recognition pipelines use facial landmarks to perform alignment. Landmarks are specific reference points on the face, such as the centers or corners of the eyes, the tip of the nose, and the corners of the mouth. A common approach uses five landmarks: two eye positions, one nose position, and two mouth positions.

Once these landmarks are detected, the system calculates a transformation that moves the face into a standardized position. One common method is a similarity transformation, which adjusts the image through rotation, scaling, and translation. Rotation corrects the tilt of the face, scaling adjusts its size, and translation moves it into the desired position. The system then crops the image around the aligned face.

More complex alignment methods can use affine transformations or three-dimensional face modeling. An affine transformation can account for additional geometric changes, including shearing, while 3D alignment methods attempt to reconstruct the facial surface and account for changes in head orientation. These approaches can be useful when the face is captured from more challenging angles, although they generally require additional computation and may introduce errors if the reconstruction is inaccurate.

Alignment is important because it reduces differences caused by the image-capture process rather than the person's identity. However, it cannot completely eliminate problems caused by extreme angles, facial obstructions, or poor image quality.

**Ethical considerations**: Alignment can also introduce performance differences if facial landmarks are detected less accurately for certain individuals. If the system cannot consistently locate facial features across different populations, the resulting recognition performance may also differ. This makes it important to test the entire pipeline rather than evaluating only the final recognition model.


## Stage 4: Feature Extraction

After the face has been aligned, the system must convert the image into a numerical representation that can be compared with other faces. This process is called feature extraction.

Modern facial recognition systems generally use deep neural networks to perform this task. The aligned face image is passed through a trained model, which produces a face embedding: a numerical vector representing the distinctive characteristics of the face. For example, an embedding might contain 512 numerical values, each contributing to the overall representation learned by the model.

Unlike traditional approaches that explicitly measure distances between facial landmarks, modern deep learning models learn complex patterns directly from facial images. These patterns can include facial shape, the relationship between different facial features, and other visual characteristics. The model learns which features are useful for distinguishing between different identities through training on large datasets containing facial images.

One influential example is FaceNet, introduced by Schroff et al. at CVPR 2015. FaceNet learns to map facial images into a numerical space in which images of the same person are positioned close together, while images of different people are positioned farther apart. It uses a training method called triplet loss, which compares three images: an anchor image, another image of the same person, and an image of a different person. The model is trained to make the distance between the two matching images smaller than the distance between images of different people.

Another influential method is ArcFace, introduced at CVPR 2019. ArcFace improves the separation between identities by introducing an angular margin during training. In simpler terms, it encourages the model to produce embeddings that are more distinguishable from one another, making it easier to recognize individuals accurately.

Once the embedding is generated, it can be stored as a numerical representation of the person's face. This is particularly useful because storing and comparing numerical vectors is generally more computationally efficient than repeatedly processing and comparing entire images.

**Ethical considerations**: Face embeddings should still be treated as sensitive biometric information. Although an embedding is not a conventional photograph, it contains information that can be used to distinguish and identify an individual. Collecting and storing these representations therefore creates privacy and security risks. Systems should limit access to embeddings, protect them through appropriate security measures, and establish policies for how long they are retained.
<img width="700" height="367" alt="1_WztM6W9NJYGeJI2FFtMA1g" src="https://github.com/user-attachments/assets/39792725-a128-4061-948c-63913398c057" />

_The aligned facial image is passed through a deep neural network, which converts the visual information into a numerical face embedding. The embedding represents learned facial characteristics and allows the system to compare faces mathematically rather than comparing entire images._

## Stage 5: Face Identification

The final stage is face identification, in which the newly generated face embedding is compared against embeddings stored in a database. The goal is to determine whether the new face belongs to an individual who has already been registered in the system.

A facial recognition database typically contains a collection of registered identities and their associated face embeddings. Each entry may include an identifier, one or more face embeddings, and relevant registration information. For example, a smartphone might store an embedding representing its owner's face, while an airport security system might maintain a much larger database containing embeddings associated with registered travelers.

When a new face is captured, its embedding is compared against the stored embeddings to determine whether a sufficiently similar representation exists. Some systems store multiple embeddings for each person, allowing them to account for differences in lighting, facial expression, or camera angle. In these cases, the system may compare the new embedding against multiple registered representations before deciding whether a match exists.

### Similarity Metrics

To compare two embeddings, the system uses a mathematical similarity or distance metric. Two commonly used approaches are cosine similarity and Euclidean distance.

Cosine similarity measures the angle between two vectors rather than their absolute numerical distance. It produces a value between -1 and 1, where a value closer to 1 indicates that the vectors point in similar directions. This makes it useful for comparing facial embeddings because it focuses on the direction of the numerical representations rather than their magnitude.

For example, consider two simplified face embeddings:

A = [1, 2, 3]

B = [2, 4, 6]

These vectors point in exactly the same direction, so their cosine similarity is 1, even though their numerical values are different.

Euclidean distance, on the other hand, measures the straight-line distance between two points in numerical space. A smaller distance indicates that two embeddings are more similar. Using the same example, the Euclidean distance between A and B is approximately 3.74, even though their directions are identical.

The main difference is that cosine similarity focuses on the angle between vectors, while Euclidean distance considers their actual numerical separation. Cosine similarity is useful when the direction of an embedding is more important than its magnitude. Euclidean distance is useful when the model has been trained so that the distance between embeddings directly represents differences in identity. FaceNet, for example, was specifically designed around Euclidean distances.

In practice, many modern recognition systems normalize embeddings before comparing them. Normalization scales a vector so that its length, or magnitude, equals 1. This makes cosine similarity and Euclidean distance closely related: for two normalized vectors, minimizing Euclidean distance is equivalent to maximizing cosine similarity. The appropriate metric therefore depends on how the recognition model was trained and how its outputs are calibrated.

<img width="511" height="128" alt="cosine-similarity-formula-equivalent" src="https://github.com/user-attachments/assets/0c8d3af2-a35b-46a9-beb5-2440deb397a8" />

_The newly generated embedding is compared against previously stored embeddings in the recognition database. A similarity score or distance is calculated, and the system uses a predetermined threshold to decide whether the two representations belong to the same person._

### Matching Thresholds and Recognition Decisions

After calculating the similarity or distance between two embeddings, the system must determine whether they represent the same person. This decision is made using a matching threshold.

For cosine similarity, a match is generally accepted when the similarity score exceeds a specified threshold. For Euclidean distance, a match is accepted when the distance falls below a specified threshold.

For example, imagine that a system uses a cosine similarity threshold of 0.85. If the similarity between two embeddings is 0.92, the system accepts them as a match. If the similarity is 0.73, it rejects the match. These numbers are illustrative; real thresholds depend on the model, dataset, and intended application.

Choosing the threshold involves balancing two types of errors:
* **False positive**: The system incorrectly identifies two different people as the same person. For example, an unauthorized individual might be incorrectly accepted as the owner of a device.
* **False negative**: The system fails to recognize two images of the same person. For example, a legitimate user might be denied access because their appearance or the lighting has changed.

Increasing the similarity threshold makes the system more restrictive, reducing false positives but potentially increasing false negatives. Lowering the threshold makes the system more permissive, reducing false negatives but potentially increasing false positives.

The appropriate threshold depends on the consequences of making an incorrect decision. For a personal smartphone, a false negative might simply require the owner to enter a passcode. In contrast, a false positive in a law enforcement identification system could result in an innocent person being incorrectly associated with a crime. Therefore, systems used in high-consequence environments should be evaluated much more carefully, and automated matches should not necessarily be treated as definitive proof of identity.

### One-to-One Verification vs. One-to-Many Identification

There are also two different ways that facial recognition systems can perform matching.

One-to-one verification compares a newly captured face against a specific registered identity. For example, when unlocking a smartphone, the system compares the user's face against the previously registered face of the phone's owner. The system only needs to determine whether the two representations belong to the same person.

One-to-many identification compares a newly captured face against a large database of registered identities. For example, an airport surveillance system might attempt to determine whether a person appearing in a camera feed matches anyone in a watchlist. This process is more computationally demanding because the system must search across many possible identities. It can also increase the consequences of false matches, particularly when an incorrect identification leads to additional investigation or surveillance.

**Ethical considerations**: The distinction between these two applications is important. Voluntary one-to-one authentication, such as unlocking a personal device, generally involves a more limited purpose than identifying individuals in public spaces without their knowledge. One-to-many identification can enable large-scale surveillance and create risks when people are incorrectly matched against watchlists. Engineers and organizations should therefore consider not only whether a system can identify someone, but also whether it should be used for that purpose.

## Limitations and Ethical Considerations

Although facial recognition has become increasingly sophisticated, several limitations must be considered before deploying it.

One major concern is demographic bias. In its 2019 report, Face Recognition Vendor Test (FRVT) Part 3: Demographic Effects, the National Institute of Standards and Technology (NIST) found that many facial recognition algorithms exhibited differences in error rates across demographic groups. In particular, some algorithms produced substantially higher false positive rates for certain racial groups, as well as differences associated with age and sex. Importantly, these differences varied between algorithms, meaning that performance should be evaluated for the specific system being deployed rather than assumed to be consistent across all facial recognition technologies.

Another concern is image quality. Poor lighting, low resolution, extreme camera angles, and facial obstructions can all reduce recognition accuracy. These problems can disproportionately affect individuals depending on the environment in which the technology is deployed. NIST has also noted that poor photography, including inadequate lighting and camera positioning, can contribute to demographic differences in false negative rates.

Privacy is another significant issue. Facial data is particularly sensitive because it is directly associated with an individual's physical identity and cannot easily be changed if compromised. Unlike a password, a person's face cannot simply be replaced after a data breach. Furthermore, facial recognition systems can collect and retain biometric information without individuals fully understanding how it will be used. When deployed in public spaces, they may also enable continuous identification and monitoring of people's activities.

To reduce these risks, organizations should clearly communicate when biometric information is being collected, obtain consent where appropriate, limit data collection to what is necessary, and establish strict retention and deletion policies. They should also protect stored embeddings against unauthorized access and evaluate their systems for demographic differences before deployment.

Ultimately, the ethical implications of facial recognition depend not only on the accuracy of the technology but also on how, where, and why it is used. A system that is appropriate for voluntary smartphone authentication may not be appropriate for identifying individuals in public spaces. Technical performance alone is therefore not sufficient to establish that a facial recognition application is ethical.

## Conclusion

Facial recognition consists of five interconnected stages: image acquisition, face detection, face alignment, feature extraction, and face identification. Each stage contributes to the system's ability to transform an image into a numerical representation and determine whether it matches a registered individual. Improvements in camera technology, neural network architectures, facial alignment, and embedding models have made these systems increasingly capable. However, their performance still depends on image quality, model design, database composition, and the matching thresholds used to make recognition decisions.

Understanding these stages also reveals why facial recognition requires careful ethical consideration. Errors can lead to incorrect identifications, demographic differences can produce unequal outcomes, and the collection of biometric information can threaten individual privacy. As facial recognition becomes more widespread, engineers must consider not only how to make these systems more accurate, but also how to make their use transparent, secure, fair, and appropriate for the situations in which they are deployed.

## References

1. Deng, J., Guo, J., Ververas, E., Kotsia, I., & Zafeiriou, S. (2020). RetinaFace: Single-shot multi-level face localisation in the wild. Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR).
2. Guo, J., Deng, J., Lattas, A., & Zafeiriou, S. (2022). Sample and computation redistribution for efficient face detection. International Conference on Learning Representations (ICLR).
3. Schroff, F., Kalenichenko, D., & Philbin, J. (2015). FaceNet: A unified embedding for face recognition and clustering. Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition (CVPR), 815–823. https://doi.org/10.1109/CVPR.2015.7298682
4. Deng, J., Guo, J., Xue, N., & Zafeiriou, S. (2019). ArcFace: Additive angular margin loss for deep face recognition. Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR). https://doi.org/10.1109/CVPR.2019.00482
5. Grother, P., Ngan, M., & Hanaoka, K. (2019). Face Recognition Vendor Test (FRVT) Part 3: Demographic Effects. National Institute of Standards and Technology (NIST), NISTIR 8280. https://doi.org/10.6028/NIST.IR.8280
6. Information Commissioner's Office (ICO). Facial recognition technology and surveillance. https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/cctv-and-video-surveillance/