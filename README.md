Invisible Cloak Effect 🧥

A Harry Potter-inspired invisible cloak effect using Python and OpenCV. Hold up a red cloth in front of your webcam and watch it become transparent — replacing the cloth with the background behind you in real time.

How It Works

The script captures a static background frame when it starts.
It then detects red-colored pixels in each live webcam frame using HSV color masking.
The red region (your "cloak") is replaced with the corresponding region from the captured background.
The result is composited and displayed — making the cloak appear invisible.


Demo

Point your webcam at a red cloth or jacket. The cloth will appear to vanish, showing the background through it.


Requirements

Python 3.x
OpenCV
NumPy

Install dependencies:
pip install opencv-python numpy


Usage

python invisiblecloak.py
Steps:

Run the script.
Stay out of frame for the first 3 seconds — this captures your background.
Hold up a red cloth in front of the camera.
Watch the magic happen!
Press q to quit.


Configuration

You can tune the red color detection ranges in the script to match your specific cloth:
python# Lower red range
lower_red1 = np.array([0, 120, 70])
upper_red1 = np.array([10, 255, 255])

# Upper red range (wraps around in HSV)

lower_red2 = np.array([170, 120, 70])
upper_red2 = np.array([180, 255, 255])
Adjust the HSV values if your cloth isn't being detected correctly. You can use tools like cv2.inRange() tests or an HSV color picker to find the right range.

Tips for Best Results

Use a bright, solid red cloth with no patterns.
Ensure good, consistent lighting in the room.
Keep the background static — movement after startup will cause ghosting.
A plain background works better than a cluttered one.


Project Structure

invisiblecloak.py   # Main script
README.md           # This file

How the Masking Works

StepDescriptionBackground captureStores a clean frame at startupHSV conversionConverts each frame to HSV color space for better color detectionRed maskingCreates a binary mask for red pixels (two ranges to cover the full red hue wrap)Morphological opsRemoves noise and fills gaps in the maskCompositingBlends the background (where cloak is) with the live feed (everywhere else)

Limitations

Only works with red colored cloth (by default).
Sensitive to lighting changes after background capture.
May struggle with complex or dynamic backgrounds.

License

This project is open source and free to use for educational purposes.
