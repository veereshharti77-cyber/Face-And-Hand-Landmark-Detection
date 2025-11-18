# Face and Hand Landmark Detection

This project is a Python script that performs real-time face and hand landmark detection using OpenCV and MediaPipe. It captures video from your webcam, processes it to detect facial contours, right hand, and left hand landmarks, and displays the results with FPS information.

## Requirements

- Python 3.x
- OpenCV (cv2)
- MediaPipe
- NumPy (usually comes with OpenCV)

## Installation

1. Clone or download this repository.
2. Install the required dependencies:

   ```
   pip install opencv-python mediapipe
   ```

## Usage

Run the script using Python:

```
python cg.py
```

- The script will open a window showing the webcam feed with detected landmarks.
- Facial landmarks are drawn in magenta and cyan.
- Hand landmarks are drawn with connections.
- FPS is displayed in the top-left corner.
- Press 'q' to quit the application.

## How it Works

- Uses MediaPipe's Holistic model for detecting face, pose, and hand landmarks.
- Processes each frame from the webcam.
- Draws landmarks on the image and calculates FPS.
- Displays the result in real-time.

## Notes

- Ensure your webcam is accessible and not in use by other applications.
- Adjust detection and tracking confidence in the code if needed.
