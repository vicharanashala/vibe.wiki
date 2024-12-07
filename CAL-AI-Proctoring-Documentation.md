The AI proctoring components used in this project are: 

* Pose Detection
* Web Gaze Detection (To be replaced with Pose Detection)
* Human speech detection
* Multi-Person detection
* Hands and Blur detection

# Pose Detection

This React component uses Mediapipe's Pose and FacePose detection model to detect the coordinates of the person in the camera. The model has been customised to be working as per the need which now marks 3 coordinates, 2 eyes and 1 nose and does the job of - detecting if the student is watching the lecture, and checking if the person is showing a lot of distraction while watching the lecture, and flag the user in case the user is showing a lot of distraction.

## Model Types and Frameworks/Libraries:
-  **Regression and Landmark Detection**
-  **Mediapipe Pose:** A framework for detecting the human pose landmarks
-  **React JS:** Using TypeScript to make the model work as per react frontend configuration

## General Information
- **Training Dataset:** 
    - Mediapipe Pose is pre-trained on diverse datasets of human poses, making it robust to various user scenarios, lighting conditions, and camera qualities.

- **Model Source:**
    - The Mediapipe Pose model is accessed via a CDN: https://cdn.jsdelivr.net/npm/@mediapipe/pose/

- **Potential Pitfalls**
    - Environmental Challenges: Poor lighting and low-resolution webcams can impact detection accuracy.

- **Real-Time Constraints:**
    - High computational load on low-performance devices may cause lag or frame drops.

- **Edge Cases:** Poses with occlusions or extreme tilts can result in false negatives or misalignments

## Implementation
   Integration
   The Face Pose Detection System is integrated into a React-based frontend, utilizing the Mediapipe Pose library for real-time detection.

- **Core Functionalities**
1. Pose Detection Logic
        - Captures a live video feed using the browser's webcam.
        - Processes each video frame to detect key landmarks (e.g., nose, leftEye, rightEye).
        - Calculates key metrics:
             - Nose-Eye Distance: Indicates alignment and focus.
             - Eye Spacing: Detects if the user is looking away.

2. Visual Feedback
        - Draws bounding boxes on a canvas overlay to highlight whether the user is within the focus area.
        - Updates the status (e.g., "User inside the frame", "Focus on the lecture!") in real-time.

3. Frontend Integration
        - React's useEffect initializes Mediapipe Pose and manages the detection logic dynamically.
        - React state (useState) and references (useRef) handle live pose data and UI updates.

## Future Prospects
### Enhancements
1. Detection Accuracy
        - Extend the landmark set to include shoulders and mouth for more comprehensive posture tracking.
        - Fine-tune thresholds for eye spacing and nose-eye alignment to reduce false positives.
2. Multimodal Feedback
        - Combine pose detection with emotion recognition via facial expressions or audio analysis.

### Scalability
- Enable support for multiple user detection in group settings (e.g., classrooms, team meetings).
- Optimize the system for mobile devices and low-power environments.

### Extended Applications
- Healthcare: Use for real-time posture correction during physiotherapy or fitness routines.
- VR/AR Integration: Incorporate into virtual reality environments for immersive feedback.
- Data Analytics: Add dashboards to monitor and visualize attention trends for educators and managers.

# VAD

## 1. Overview
- **Purpose**: The Voice Activity Detection (VAD) system aims to detect speech activity in real-time audio streams, helping to distinguish between speech and non-speech segments. This can be applied in making sure that the student focuses on the content and is not distracted in speaking to someone else. This will also ensure that the student is not receiving any kind of verbal help.
- **Model Types**: Classification Model
- **Frameworks/Libraries**: 
  - **MediaPipe** (for audio classification and hands detection)
  - **TensorFlow Lite** (for running the model efficiently in the browser)
  - **JavaScript** (for handling the front-end and integration with audio APIs)

## 2. Models
- **General Information**:
  - The primary model used for voice activity detection is a **pre-trained audio classifier**, utilizing a **TensorFlow Lite** model (`yamnet.tflite`). This model is capable of detecting various sound categories, including speech, based on audio input.
  - The classifier is designed to run efficiently in the browser environment, making it suitable for real-time audio classification.
  - **Model Source**: The `yamnet.tflite` model is pre-trained and can be obtained from TensorFlow or similar sources.
  - **Potential Pitfalls**:
    - **Audio Quality**: The accuracy of the VAD system depends on the quality of the microphone input. Poor-quality microphones or noisy environments may lead to false positives or false negatives in speech detection.
    - **Real-Time Processing**: Handling real-time audio streams in the browser can be computationally intensive, which may lead to delays or performance issues on lower-end devices.

## 3. Implementation
- **Integration**:
  - The voice activity detection system is integrated with a **React frontend** using the **MediaPipe API** for audio classification.
  - The frontend uses an **AudioContext** to capture audio from the user's microphone. The captured audio is processed in real-time, and the `yamnet.tflite` model is used to classify the audio data to determine whether speech is present.
  - **AudioClassifier** from MediaPipe is initialized, and a script processor is used to handle the audio data in chunks.
  - The system continuously checks for the presence of speech and logs "Speaking detected" when it is heard.

## 4. Future Prospects
- **Model Improvements**: Future versions of the system could decrease computation intensity by integrating more specialized models.

# Web Gaze Detection:

## 1. Overview

**Purpose:**  
This project leverages browser-based eye-tracking to improve user experience in web applications by detecting where on the screen a user is looking. Using WebGazer.js, a client-side machine learning library, the system correlates webcam-based eye features with screen coordinates. In a proctored training environment, this can help ensure that students remain attentive and engaged.

**Model Types:**  
- **Regression:** The solution uses regression techniques internally (e.g., ridge regression) to map detected eye features to screen coordinates.

**Frameworks/Libraries:**  
- **WebGazer.js:** An in-browser eye-tracking library that uses ML to estimate gaze positions.
- **React:** A front-end library for building dynamic user interfaces.

---

## 2. Models

**General Information:**  
WebGazer.js trains the model on-the-fly, using calibration points that the user fixates on. Each calibration point provides a known screen position, allowing the model to learn how the user’s unique facial and eye attributes map to coordinates.

- **Training Data Set:**  
  Generated interactively from the user’s gaze. As the user looks at predefined positions on the screen, these positions form a labeled dataset for gaze estimation.

- **Model Source:**  
  The model is embedded in WebGazer.js, which is open-source and runs all ML computations in the browser. There is no need for external ML infrastructure.

- **Potential Pitfalls:**  
  - **Lighting Conditions:** Poor or changing lighting can reduce accuracy.
  - **Camera Quality & Position:** Non-ideal webcam positioning or low resolution can hamper gaze detection.
  - **User Movement:** Shifting posture or angle can degrade accuracy after calibration.
  - **Limited Calibration:** Inadequate calibration data leads to less reliable gaze predictions.

---

## 3. Implementation

**Integration with the Frontend:**  
The component initializes WebGazer on mount. The workflow is:

1. **Initialization:**  
   Checks for `window.webgazer`. If found, sets regression parameters and starts video capture.

2. **Calibration:**  
   Displays a sequence of points on the screen. After each point, `window.webgazer.recordScreenPosition(x, y, "click")` is called to build the calibration dataset.

3. **Real-Time Inference:**  
   Once calibration is complete, WebGazer provides continuous gaze coordinates. The component uses these to determine if the user’s gaze is within a certain viewport region.

4. **UI and Controls:**  
   React handles the display of calibration instructions, prompts the user to begin calibration, and shows real-time status updates post-calibration.

---

## 4. Future Prospects

- **Adaptive Calibration:**  
  Automate re-calibration if the user’s position shifts or over time for sustained accuracy.

- **Advanced Models:**  
  Integrate with other ML frameworks (TensorFlow.js) or incorporate facial landmark models for enhanced precision.

- **Contextual UI Actions:**  
  Implement actions triggered by gaze position (e.g., auto-scroll, highlight UI elements) to improve user experience.

- **Analytics & Improvement:**  
  Collect anonymized gaze data (with consent) to continually refine and improve models and UX strategies.



# Multi-Person Detection Model

## 1. Overview
- **Purpose**: The Multi-Person Detection system is designed to raise flags when there are multiple people in the camera feed, ensuring that the student is alone in the room while using the platform.
- **Model Types**: Object Detection (detecting and classifying people within images or video frames).
- **Frameworks/Libraries**: 
  - **COCO-SSD** (for object detection, particularly focused on detecting people)
  - **TensorFlow.js** (for running the object detection model in the browser)
  - **React** (for frontend integration)
  - **HTML5 Canvas API** (for drawing bounding boxes and displaying results)

## 2. Models
- **General Information**:
  - The primary model used for multi-person detection is the **COCO-SSD** model, which is pre-trained on the COCO dataset. This model is designed to detect a wide range of objects, including people, animals, and everyday items.
  - **Model Source**: The COCO-SSD model is provided by TensorFlow and is pre-trained on the COCO dataset, which contains a variety of labeled images for object detection tasks.
  - **Potential Pitfalls**:
    - **Accuracy in Real-World Scenarios**: While the COCO-SSD model is powerful, its accuracy can be impacted by factors like lighting conditions, occlusion (when people are partially hidden), and video resolution.
    - **Performance**: Real-time detection in the browser can be computationally intensive, particularly with multiple objects. The performance may degrade on lower-end devices or if there are too many objects in the frame.

## 3. Implementation
- **Integration**:
  - The multi-person detection system is integrated with a **React frontend**. The video stream is captured via the browser's **getUserMedia** API, which provides access to the user's webcam.
  - The **TensorFlow.js** library is used to load and run the pre-trained COCO-SSD model in the browser. Every 200ms, the system processes the video frame to detect people and draw bounding boxes around them.
  - The results are displayed using the **HTML5 Canvas API**. The bounding boxes are drawn over the video feed, and the number of detected people is updated in real-time on the UI.
  - The system runs in the background continuously detecting people as long as the webcam feed is active.

## 4. Future Prospects
- **Model Improvements**: Efforts can be made to reduce the computational intensity of the component.




