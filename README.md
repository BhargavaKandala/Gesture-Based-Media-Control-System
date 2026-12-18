# Hand Gesture Controlled Music Player

A Python-based computer vision project that lets you control music playback and system volume using hand gestures in front of your webcam.

The project uses **OpenCV** and **MediaPipe** to detect and track hand movements in real time. Specific gestures trigger media controls, while the distance between the thumb and index finger can be used to adjust system volume.

## Features

- **Play / Pause:** Show an open palm or close your right hand into a fist.
- **Previous Track:** Raise only your right index finger.
- **Next Track:** Raise only your left index finger.
- **Volume Control:** Use your left hand's thumb and index finger distance to adjust system volume when volume-control mode is active.
- **Real-time Hand Tracking:** Displays hand landmarks and connections detected by MediaPipe.
- **Visual Feedback:** Shows the current action and volume percentage on screen.
- **Gesture Animation:** Displays a waveform between the index fingertips while music is playing.

## Technologies Used

- Python
- OpenCV
- MediaPipe Tasks API
- PyAutoGUI
- NumPy
- PyCAW
- COMtypes

## Project Structure

```text
Gesture-Controlled-Music-Player/
│
├── Handtracker.py
├── hand_landmarker.task
├── README.md
└── requirements.txt
```

`hand_landmarker.task` is the MediaPipe hand landmark model required for hand detection. Keep it in the project directory.

## Requirements

- Windows operating system
- Python 3.9 or a compatible version supported by the installed MediaPipe release
- A working webcam
- An active audio output device

## Installation

**1. Clone the repository**

```bash
git clone <YOUR_REPOSITORY_URL>
cd Gesture-Controlled-Music-Player
```

**2. Create a virtual environment**

```bash
python -m venv venv
```

**3. Activate the environment**

```bash
venv\Scripts\activate
```

**4. Install dependencies**

```bash
pip install opencv-python mediapipe pyautogui numpy pycaw comtypes
```

Alternatively, if a `requirements.txt` file is available:

```bash
pip install -r requirements.txt
```

**5. Verify the model file**

Ensure that `hand_landmarker.task` is present in the project directory. The application uses this file for MediaPipe hand tracking.

If it is missing, obtain the compatible MediaPipe Hand Landmarker task model and place it beside `Handtracker.py`.

## Running the Project

Start the application using:

```bash
python Handtracker.py
```

The webcam window will open and begin detecting your hands.

Press **Q** to close the application.

## How It Works

1. The webcam captures live video frames.
2. OpenCV processes the frames and prepares them for hand detection.
3. MediaPipe identifies hand landmarks and determines whether the detected hand is left or right.
4. The application interprets finger positions to recognize predefined gestures.
5. PyAutoGUI sends media-control commands to the system.
6. PyCAW adjusts the Windows master volume using the distance between the left thumb and index finger.

The application also provides visual feedback by drawing hand landmarks, connecting lines, gesture indicators, and volume information on the webcam feed.

## Notes

- The application is designed for Windows because system volume control uses PyCAW.
- Keep your hands visible within the webcam frame for reliable tracking.
- Good lighting and a clear background can improve detection of Gestures.
- Some gestures are subject to a short cooldown to prevent repeated accidental commands.

## Author

**Bhargava Kandala**

A computer vision project exploring real-time hand tracking and touchless human-computer interaction.
