# AI Virtual Mouse Using Hand Gesture Recognition

## Project Overview
AI Virtual Mouse is a computer vision-based application that allows users to control a computer using hand gestures without a physical mouse.

The system uses a webcam to detect hand landmarks in real time and converts hand gestures into mouse operations.

## Features
- Real-time hand tracking
- Cursor movement
- Left click
- Right click
- Double click
- Screenshot capture
- Touchless computer interaction

## Technologies Used
- Python 3.11
- OpenCV
- MediaPipe
- PyAutoGUI
- NumPy
- Pynput
- Jupyter Notebook

## Project Structure
- virtualmouse.ipynb - Main application
- util.py - Angle and distance calculations
- requirements.txt - Required dependencies

## Installation
1. Install Python 3.11.
2. Download or clone this repository.
3. Install the required libraries:

   pip install -r requirements.txt

4. Open virtualmouse.ipynb in Jupyter Notebook.
5. Run the notebook and perform hand gestures in front of the webcam.
6. Press Q in the camera window to exit.

## How It Works
1. Captures live video using a webcam.
2. Detects hand landmarks using MediaPipe.
3. Calculates finger angles and distances.
4. Recognizes hand gestures.
5. Performs corresponding mouse operations.

## Future Enhancements
- Gesture-based scrolling
- Improved cursor accuracy
- Gesture customization
- Click and screenshot cooldown

## Conclusion
This project demonstrates the application of computer vision and human-computer interaction to create a touchless mouse control system.
