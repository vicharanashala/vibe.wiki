The AI proctoring components used in this project are: 

* Multi-Person detection
* Human speech detection
* Hands and Blur detection

# Multi-Person Detection Component

This React component uses the TensorFlow.js COCO-SSD model to detect and count the number of people in a live webcam feed. It processes video frames in real-time and overlays bounding boxes for detected individuals.

## Key Features
- **Webcam Integration**: Accesses the user's webcam feed and streams it for analysis.
- **Real-Time Detection**: Uses the COCO-SSD model to detect objects in the video feed and identifies people with a confidence threshold of 60%.
- **Bounding Box Visualization**: Draws bounding boxes and labels on a canvas overlay to display detected individuals.
- **Dynamic People Counting**: Updates the count of detected people in real-time.

## Implementation Overview
1. **Webcam Setup**:
   - Uses the `navigator.mediaDevices.getUserMedia` API to access the webcam and display the feed in a hidden video element.

2. **Model Loading**:
   - Loads the pre-trained COCO-SSD model asynchronously.

3. **Detection and Rendering**:
   - Processes video frames at regular intervals (200ms) to detect objects.
   - Filters predictions for "person" class with a confidence score above 0.6.
   - Draws bounding boxes and labels on a `<canvas>` element and updates the live people count.

4. **Cleanup**:
   - Stops the webcam stream when the component is unmounted to free resources.

## Dependencies
- **TensorFlow.js**: For running the COCO-SSD model in the browser.
- **COCO-SSD Model**: Pre-trained model for object detection.

## Why COCO-SSD?
This model has been chosen for its simplicity and ease of use. We are open to suggestions on utilizing other models.

## Usage
The component renders a counter showing the number of people detected. The video feed and canvas are hidden from view but used for processing.

```tsx
<MultiPersonDetection />



# Voice Activity Detection Component

This React component implements a **Voice Activity Detection** system using the Mediapipe Audio Classifier. It listens to audio input, detects speech activity, and logs when speech is detected with a confidence score.

## Key Features
- **Audio Classifier Initialization**: Downloads and caches the model (`yamnet.tflite`) using the browser's Cache API to minimize re-fetching.
- **Audio Streaming**: Accesses the user's microphone using `getUserMedia` and processes audio in real-time.
- **Speech Detection**: Classifies audio data and identifies speech if its confidence score exceeds 0.5.

## Implementation Overview
1. **State Management**:
   - `audioClassifier`: Stores the initialized audio classifier instance.
   - `audioCtx`: Manages the audio context for processing streams.

2. **Model Caching**:
   - `cacheModel` function ensures the model is fetched only once and reused from the cache.

3. **Real-Time Audio Classification**:
   - The microphone stream is connected to an `AudioContext` and processed via a `ScriptProcessorNode`.
   - Audio frames are classified, and results are analyzed to detect speech activity.

4. **Asynchronous Initialization**:
   - `useEffect` triggers audio classifier setup on component mount.

## Dependencies
- **Mediapipe Audio Tasks**: For audio classification and WASM-based model inference.
- **Browser APIs**: Utilizes `navigator.mediaDevices` for microphone access and Cache API for model storage.

## Why Mediapipe?
We have tried other models such as VAD.js, ricky0123/vad and the web browser's integrated Web Speech API. However, issues lik browser compatibility and detection of non-human sounds or background noises were faced. This Mediapipe model is capable of detecting human speech in all languages.

## Usage
The component renders a heading and message, indicating it's actively listening for voice activity. Logs speech detection in the console.

```tsx
<VoiceActivityDetection />

