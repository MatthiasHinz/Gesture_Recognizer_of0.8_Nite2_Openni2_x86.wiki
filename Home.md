Welcome to the IGI Gesture Recognizer wiki!

## Releases
Download the latest release from here:

Version 0.3 pan + zoom, signals for lost & found hands <br>
https://docs.google.com/uc?id=0B4wzNBjPPPQcaGFxOVZrRjZKMkE&export=download

Old releases:
Version 0.2 with test gestures (DTW algorithm)<br>
https://docs.google.com/uc?id=0B4wzNBjPPPQcNWJjQWdqbFo5cmc&export=download


##  How to run
Run the GRT_Predict.exe -file with your Kinect connected

If you use Microsoft Kinect for windows, you will have to install an additional driver (SDK):
http://www.microsoft.com/en-us/kinectforwindowsdev/Downloads.aspx

To Initialize hands, wave your right hand first, than wave your left hand than. If your hands get lost, put them down and wait for 15 seconds or so. Than repeat the procedure.

### Gestures and functionality


1. grab with left hand (grab gesture) --> left mouse down
2. release left hand (release gesture) --> left mouse up
3. click with any hand (push your hand/arm/fingertips forward) --> +-key
4. grab with left hand and click with the other hand --> -key

--> <b>How to pan:</b> grab with your left hand, then pan with your right hand whereas your left hand stays still<br>
--> <b>How to zoom in:</b> "click" with one of your hands <br>
--> <b>How to zoom out:</b> "click" with your right hand while holding the grab position with your left hand

**Shortcuts for lost and found hands:** <br>
  ctrl + shift + F1: found right hand <br>
  ctrl + shift + , (comma): lost right hand <br>
  ctrl + shift + l is now: lost left hand <br>
  ctrl + shift + k is now: found left hand <br>

_Shortcuts for testing (**version 0.2 only**, use right hand): <br>_
_Draw an S --> strg-s <br>_
_Draw an X --> strg-q <br>_
_Draw an A (without a function) <br>_

## Source setup

1. Clone this repository on your desktop
`clone https://github.com/MatthiasHinz/Gesture_Recognizer_of0.8_Nite2_Openni2_x86.git`

2. Download & Install Openni 2 and Nite 2, both in x86-version.
  * http://www.openni.org/openni-sdk/
  * http://www.openni.org/files/nite/

3. Build with Visual Studio 2012. Run with Kinect. It should work immediately