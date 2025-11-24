# Moving-Object-Detection-using-Background-Subtraction
# Overview of the project
This project implements a moving object detection system, a core technique in computer vision and image processing. It compares multiple consecutive video frames to segment and isolate moving targets from the stationary background. This process is crucial for applications like video surveillance and activity recognition.
# Features
1. Background Extraction: Calculates median and average frames from a sample set to establish a robust background model.
2. Background Removal (Foreground Isolation): Uses absolute difference between the current frame and the median background to extract only the moving objects.
3. Image Processing Pipeline: Applies Gaussian Blur for noise reduction and Thresholding (including OTSU) for clear binarization of the moving objects.
4. Contour & Bounding Box Generation: Identifies continuous points of similar intensity (contours) and draws rectangular bounding boxes around the detected moving  objects for clear visualization.
5. Video Compilation: Processes the entire input video frame-by-frame and compiles the output video with detected objects highlighted.
# Technologies/Tools Used
The implementation relies heavily on a computer vision library such as OpenCV (cv2 functions are mentioned).
# Steps to Install & Run the Project
1. Setup Environment: Ensure the required computer vision library (e.g., OpenCV) is installed in your environment.
2. Acquire Video Input: Place the video file you wish to process in the project directory or specify its path in the main script.
3. Execution: Run the main script. The script will perform the detection process frame-by-frame.
4. View Output: The output video, with the moving objects tracked by bounding boxes, will be created in the designated media file location.
# Instructions for Testing
1. Visual Verification: Compare the original input video with the output video. Verify that the bounding boxes accurately track the moving objects and that stationary areas are correctly ignored.
2. Parameter Tuning: Test the system with different video inputs and assess the impact of parameters like the number of random frames used for background extraction, the Gaussian blur kernel size, and the thresholding value on detection accuracy.
# Problem Statement
The challenge is to reliably and efficiently detect moving objects in a video feed by effectively segmenting the foreground (moving targets) from the background (stationary area).
# Scope of the Project
This project focuses on implementing a background subtraction technique, specifically using median and average frame calculation for background modeling, followed by an absolute difference to isolate motion. The output includes clear visualization of detected moving objects using contours and bounding boxes.
# Target Users
Developers and researchers working in fields such as video surveillance, activity recognition, road condition monitoring, and general computer vision applications that require isolating and tracking motion.
# High-level Features
1. Robust background modeling via median/average frames. * Foreground segmentation using absolute difference
2. Noise removal and binarization.
3. Contour extraction and bounding box creation for motion tracking.
