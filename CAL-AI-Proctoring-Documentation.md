The AI proctoring components used in this project are: 

* Pose Detection
* Web Gaze Detection (To be replaced with Pose Detection)
* Hand Detection
* Blur Detection
* Human speech detection
* Multi-Person detection

# Documentation

# Pose Detection

## 1. Overview

**Purpose:**  
This project uses an AI-based Pose detection model to determine if a user’s face (specifically the nose and eyes) is centered within a designated area on the screen. By analyzing the relative positions of key facial landmarks, it can infer if the user is looking at the lecture (i.e., maintaining focus) or showing signs of distraction.

**Model Types:**  
- **Pose Estimation (Landmark Detection):** The system identifies and tracks specific facial landmarks (nose, left eye, right eye) in real-time.

**Frameworks/Libraries:**  
- **Mediapipe Pose:** Provides real-time pose landmark detection.  
- **Camera Utils (Mediapipe):** Facilitates real-time video capturing from the webcam.  
- **React:** Integrates the pose detection result into a web-based frontend interface.

---

## 2. Models

**General Information:**
- **Training Dataset:**  
  The Mediapipe Pose model is pre-trained on a large, diverse dataset of human poses and facial landmarks. The user does not need to retrain the model; it comes out-of-the-box with robust detection capabilities.
  
- **Model Source:**  
  The model is accessed via a CDN provided by Mediapipe. It runs locally in the browser, leveraging the user’s webcam feed as input.

- **Potential Pitfalls:**
  - **Lighting Conditions:** Poor lighting can reduce the reliability of landmark detection.
  - **Camera Quality & Positioning:** Low-resolution or angled webcams might fail to accurately identify landmarks.
  - **User Movement:** Rapid head movement or partial occlusion of the face can cause intermittent detection failures.
  
---

## 3. Implementation

**Integration (How the AI model integrates with the frontend):**
1. **Video Input Acquisition:**  
   The code uses `navigator.mediaDevices.getUserMedia({ video: true })` under the hood (through `Camera` from Mediapipe) to capture frames from the user’s webcam.

2. **Pose Detection with Mediapipe:**  
   Each frame from the webcam is processed by the Mediapipe Pose model, returning facial landmarks like nose ($`(x_N, y_N)`$) and eyes ($`(x_{L}, y_{L}), (x_{R}, y_{R})`$).

3. **Mathematical Computations for Focus Detection:**  
   After obtaining landmarks, the code performs geometric calculations to determine user focus:
   
   - **Checking if the Nose is Inside a Defined Box:**  
     A rectangular “center box” is drawn at coordinates $(x_{box}, y_{box})$ with dimensions width $W$ and height $H$. If the nose position $(x_N, y_N)$ (scaled to the canvas coordinate system) satisfies:  
     $`x_{box} < x_N < x_{box}+W`$ and $`y_{box} < y_N < y_{box}+H`$  
     then the user is considered “inside the frame.”
   
   - **Calculating Eye Differences:**  
     Let $`x_{L}`$ and $`x_{R}`$ be the normalized $x$-coordinates of the left and right eye landmarks respectively. The horizontal eye difference is:  
     $`eyeDiff = |x_{L} - x_{R}|`$.
   
   - **Nose-Eye Distance Calculation:**  
     To gauge if the user is looking straight ahead, we consider the midpoint of the eyes:  
     $`x_{eyeCenter} = \frac{x_{L} + x_{R}}{2}`$  
     The nose-eye distance is:  
     $`noseEyeDistance = |x_{N} - x_{eyeCenter}|`$.
   
   - **Interpreting the Metrics:**  
     If $`eyeDiff < 0.050`$ or $`noseEyeDistance < 0.0010`$, the system concludes that the user might be looking away or not maintaining a proper viewing angle. In that case, it increments a “look away” counter.
   
   By setting empirical thresholds, these distances and differences convert into actionable logic for focus detection.
   
4. **User Feedback and UI Updates:**  
   - A status message is displayed to indicate if the user is “inside the frame” or “focus on the lecture!”  
   - A “look away” count increments whenever the user seems distracted, providing a simple metric for gauging attention over time.

---

## 4. Future Prospects

- **Expanded Landmark Usage:**  
  Incorporate more facial landmarks (e.g., mouth, shoulders) for even more robust engagement metrics, such as detecting if the user is talking or nodding.

- **Temporal Analysis with Smoothing:**  
  Apply temporal averaging or filtering to the nose-eye distance and eye difference measurements to reduce noise and improve accuracy over multiple frames.

- **Multi-person Scenarios:**  
  Extend the approach to handle multiple faces simultaneously, useful in group online sessions or lectures.

- **Integration with Other Modalities:**  
  Combine gaze/pose detection with speech analysis or facial expression recognition for comprehensive user engagement tracking.

---  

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

# Hand Detection Documentation

## 1. Overview

**Purpose:**  
The hand detection component identifies and localizes human hands within an image or video frame. This is essential for various human-computer interaction tasks, gesture recognition applications, and safety monitoring systems. By leveraging machine learning models, the system can process live video feeds or static images to track the position of hands in real-time.

**Model Types:**  
- **Object Detection (Bounding Box Regression):** The model classifies whether a region contains a hand and simultaneously predicts bounding box coordinates.

**Frameworks/Libraries:**  
- **TensorFlow or PyTorch:** Common frameworks for implementing and deploying deep learning-based detection models.
- **OpenCV:** Often used for image preprocessing and post-processing tasks (e.g., drawing bounding boxes).

---

## 2. Models

**General Information:**  
Hand detection models can be trained on annotated datasets containing images of hands in various poses, lighting conditions, and backgrounds. The training data often includes bounding box annotations specifying where hands appear in the image.

- **Training Data Set:**  
  Datasets like EgoHands or custom-collected sets with labeled hand positions provide ground truth for training. Each image annotation includes bounding box coordinates `[x_min, y_min, x_max, y_max]`.

- **Mathematics (Model Explanation):**  
  A typical hand detection model outputs:
  1. **Class Scores (C):** Probability that a bounding box contains a hand vs. background (often a binary classification: hand or no-hand).  
     - **Mathematically:** For each proposed region, the model computes $`p(\text{hand})`$ and $`p(\text{no-hand})`$.  
     - Using a softmax layer, the class probability for “hand” is:
       $`p(\text{hand}) = \frac{e^{z_{\text{hand}}}}{e^{z_{\text{hand}}} + e^{z_{\text{no-hand}}}}`$

       where $`z_{\text{hand}}`$ and $`z_{\text{no-hand}}`$ are the model’s unnormalized logit outputs.

  2. **Bounding Box Regression (B):** Adjusts anchor box coordinates to tightly fit the hand.  
     - If an anchor box’s coordinates are $`(x_a, y_a, w_a, h_a)`$ and ground truth box is $`(x_t, y_t, w_t, h_t)`$, the model learns offsets $`(t_x, t_y, t_w, t_h)`$ defined as:
       $`t_x = \frac{x_t - x_a}{w_a}, \quad t_y = \frac{y_t - y_a}{h_a}, \quad t_w = \log\left(\frac{w_t}{w_a}\right), \quad t_h = \log\left(\frac{h_t}{h_a}\right)`$

     - The loss function combines classification loss (e.g., cross-entropy) and regression loss (e.g., Smooth L1):
       $`L = L_{\text{cls}}(p, p^{*}) + \lambda L_{\text{reg}}(t, t^{*})`$

       where $`p^{*}`$ and $`t^{*}`$ are the ground truth labels and offsets, and $`\lambda`$ is a weighting factor.

- **Potential Pitfalls:**  
  - **Occlusions:** Hands partially hidden by objects can be missed.  
  - **Complex Backgrounds:** Similar color tones or patterns may lead to false positives.  
  - **Lighting Variability:** Poor lighting or shadows affect detection quality.

---

## 3. Implementation

**Integration with the Frontend:**  
1. **Model Loading:**  
   A pre-trained model (e.g., a MobileNet-based detector) is loaded into the frontend using TensorFlow.js or an API endpoint returning detection results.

2. **Video/Camera Feed:**  
   The frontend captures images from the user’s webcam. Each frame is passed to the detection model.

3. **Rendering Results:**  
   Once predictions are obtained, bounding boxes and confidence scores are drawn on the video feed using the browser’s canvas element.

4. **Interaction:**  
   The detected hand regions can trigger interactive UI elements, enabling users to control the interface through gestures.

---

## 4. Future Prospects

- **3D Hand Pose Estimation:**  
  Extending beyond simple bounding boxes to fully articulated hand pose estimation.

- **Multimodal Integration:**  
  Combining hand detection with speech recognition or facial expression analysis for richer human-machine interfaces.

- **On-Device Optimization:**  
  Deploying lightweight, quantized models for real-time detection on mobile or embedded devices.

---

# Blur Detection Documentation

## 1. Overview

**Purpose:**  
The blur detection component evaluates the sharpness of an image or video frame. It is useful for quality control in image processing pipelines, ensuring that captured images meet a certain clarity threshold before being processed or analyzed.

**Model Types:**  
- **Image Quality Assessment (Non-ML or ML-based):**  
  Traditional methods rely on statistical metrics of image gradients. ML-based methods can classify images as “blurry” or “sharp” using learned features.

**Frameworks/Libraries:**  
- **OpenCV:** Commonly used for applying gradient operators (like Laplacian) and computing variance-based blur metrics.
- **TensorFlow or PyTorch (Optional):** If using a learned model that classifies blur, these frameworks train and run convolutional networks that discriminate between sharp and blurry images.

---

## 2. Models

**General Information:**  
For a simple non-ML approach, blur detection often uses the variance of the Laplacian of the image. The idea is that sharp images have strong edges and hence higher variance in the Laplacian response, while blurry images have weaker edges and lower variance.

- **Training Data (ML-based):**  
  If using an ML model, training involves labeled images (e.g., a dataset of sharp vs. blurry images). For non-ML, no training is required, only setting a threshold.

- **Mathematics (Non-ML Approach):**  
  Consider the grayscale image $`I`$. The Laplacian operator $`L`$ approximates the second spatial derivative:
  $`L(x,y) = \frac{\partial^2 I}{\partial x^2} + \frac{\partial^2 I}{\partial y^2}`$

  In discrete form, this is done using a kernel (e.g.):
  $`\begin{bmatrix}
  0 & 1 & 0 \\
  1 & -4 & 1 \\
  0 & 1 & 0
  \end{bmatrix}`$

  After computing the Laplacian image $`L`$, we calculate its variance:
  $`\sigma^2 = \frac{1}{N}\sum_{x,y}(L(x,y) - \mu)^2`$
  where $`\mu`$ is the mean of the Laplacian values and $`N`$ is the total number of pixels.
  
  A higher variance indicates a sharper image. By setting a threshold $`T`$:
  - If $`\sigma^2 < T`$, the image is considered blurry.
  - If $`\sigma^2 \geq T`$, the image is considered sharp.

- **Potential Pitfalls:**  
  - **Lighting and Noise:** Very noisy images might appear as “sharp” due to high gradient variance.  
  - **Texture Variation:** Some images are naturally low in texture (e.g., sky), leading to low variance without being truly “blurry.”  
  - **Threshold Selection:** Choosing a universal threshold $`T`$ is challenging due to scene variability.

---

## 3. Implementation

**Integration with the Frontend:**
1. **Image Acquisition:**  
   The frontend captures or receives an image frame from a webcam or file input.

2. **Laplacian Computation:**  
   Using OpenCV.js in the browser, apply the Laplacian operator to the image.

3. **Variance Calculation:**  
   Compute the variance of the resulting Laplacian image and compare it to a chosen threshold.

4. **User Feedback:**  
   Display a message or visual indicator if the image is deemed blurry. This could prompt the user to capture another image or adjust their camera focus.

---

## 4. Future Prospects

- **ML-based Classification:**  
  Incorporate a CNN trained to distinguish blurred and sharp images under various conditions, improving robustness over simple variance-based methods.

- **Adaptive Thresholding:**  
  Dynamically adjust the threshold based on scene content or use machine learning to determine scene-specific thresholds.

- **Integration with Other Quality Metrics:**  
  Combine blur detection with other image quality metrics (e.g., noise level, exposure) for comprehensive quality assessment.

---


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




