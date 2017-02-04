Welcome to the Video-Stabilization wiki!

Goal -The goal is to stabilize a video captured by a hand-held mobile phone.

Problem statement - Stabilize a video taken with sudden jerk with low loss of data and high accuracy

Approach -
Video jerk can be horizontal or vertical or angular. This method will include a 2D stabilization algorithm because the camera’s translation is not measured. 

To brief up the procedure, a video is a set of frames played one after the other at a speed which human eye cannot differentiate if they are a set of images being played. To stabilize a distorted image, we proceed frame by frame, compare the data by detecting immobile features in each frame, collect common data in each frame and edit/manipulate/eliminate frames which have noise or are distorted or have unwanted details or sudden jerks where the video continuity is lost.

Methodology
The approach in stabilizing the video involves two stages:
-	Motion Estimation
-	Motion Correction

Following is an estimate of the approach I wish to follow:
Motion Estimation
1.	Detect features - Features can be detected for mobile objects with respect to immobile objects.
Immobile objects like buildings, trees, roads, pathways will always remain stationary as compared to living beings, moving vehicles etc. 
Scope: I will be considering initially the immobile features to detect motion as the scope of my project and then expand to consider the mobile features as well.
2.	Feature extraction – To determine which frames need to be restored by detected features 
Note – feature detection and extraction can be done parallelly to improve efficiency.
 
Motion Correction
In simple terms, motion correction is to compare the detected features, hence distorted pixels, frame by frame. We then would compare the pixels along the neighboring pixels to detect motion. Depending on a particular number of features detected in consecutive frames would determine to keep the frame or discard the frame to get a video.
3.	Motion models like affine model or similarity model or homographic model or RANSAC
4.	Image correction by using approaches like mosaicing or image warping. This can even include Image smoothing for better results.
The low-end cameras generally have a rolling shutter effect due to the use of CMOS technology which also distorts the image/video.

Data source/collection 
Data used for this stabilization is by use of capturing a video using a mobile phone.

Infrastructure
Except for a mobile phone, no other infrastructure is required

Potential experimental results
Maximum stabilization of the video captured needs to be outputted with good accuracy with low loss of data. 
Various video types as follows can be enhanced (with sudden camera jitters of course as part of the capture)
-	Video captured in just one direction of the same frame

Estimate target demonstration
I plan to demonstrate video stabilization on a pre-recorded video captured at an experimental location.

Other details
There are various methods for video stabilization as follows:
-	Video stabilization can also be done using Gyroscope
-	Optical Image Stabilizer
-	Electronic Image Stabilizer
-	Comparing direct pixel brightness for each frame

Applications
Since this modern era is all about taking photos and videos; and posting it on social media, following are a few applications where video stabilization may be required.
• Smartphones • Wearable devices • Automotive • Drones • Camera

Future enhancement
• Few more video capturing methods can be tested for stabilization:
-	Video captured by rotating
-	Video captured by translating
-	Video captured by zooming
-	Video captured by rotating and translating.
• To consider various light conditions
• To enhance HD resolution videos
