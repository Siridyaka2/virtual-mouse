# virtual-mouse
🖱️ Gesture & Voice Controlled Virtual Mouse

This project allows you to control your computer mouse using hand gestures (via camera) and voice commands (via microphone). It combines OpenCV, MediaPipe, and SpeechRecognition with system automation using PyAutoGUI.

🚀 Features
✋ Gesture Controls

Move cursor → Move your index & middle fingers.

Left click → Bend index finger only.

Right click → Bend middle finger only.

Double click → Bring index & middle fingers close together.

Drag & drop → Pinch gesture (thumb + index finger).

Close window → Close palm (all fingers bent).

🎙️ Voice Commands

Mouse actions

left click, right click, double click

scroll up, scroll down

System controls

shutdown, sleep, lock system, close

Applications

open notepad

open calculator

Volume

increase volume

decrease volume

🛠️ Requirements

Install the dependencies with:

pip install opencv-python mediapipe pyautogui numpy SpeechRecognition
pip install pyaudio  # required for microphone input


⚠️ If pyaudio fails on Windows:

pip install pipwin
pipwin install pyaudio

▶️ How to Run

Clone or download this repository.

Run the script:

python virtual_mouse.py


A window will open showing your webcam feed.

Control your mouse with hand gestures.

Speak voice commands like "left click", "open notepad", etc.

Press ESC to exit.

💻 Platform Support

Windows → Full support (mouse, voice, system commands).

Linux/macOS → Most commands work, but some system-level actions (lock/sleep/shutdown) may need sudo.
Notes

Works best in well-lit environments.

Only one hand is detected at a time.

Performance may vary depending on camera and microphone quality.
