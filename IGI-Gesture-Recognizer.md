Welcome to the IGI Gesture Recognizer wiki!

This gesture recognizer was developed for the master-level course "Interacting with Geograpic information" in Winter Term 2013/14 at Institute for Geoinformatics (ifgi) / University of Muenster. It is a major contribution to a study project that was set out to build a multimodal GIS. The overall Project outcomes were two distinct browser-based map applications that interface with integrated gesture- and with voice controls.

1. [Releases] (#wiki-releases)
2. [How to run] (#wiki-how-to-run)
3. [Source setup] (#wiki-source-setup)
4. [Architecture] (#wiki-architecture)
4. [Training app] (#wiki-training-app)
5. [Final Report] (#wiki-final-report)
5. [References and resources] (#wiki-references-and-resources)

## Releases
Download win32 binaries for the latest releases from here:

**Version 0.4 (Final project release)**<br>
https://docs.google.com/uc?id=0B4wzNBjPPPQcSG0wbnRZVlZDa3M&export=download
* Improved hand recognition supported by full body tracker
* New postures for zoom in and zoom out
* Escape, Tab and Back Tab postures

**Old releases:**<br>
Version 0.3 pan + zoom, signals for lost & found hands <br>
https://docs.google.com/uc?id=0B4wzNBjPPPQcaGFxOVZrRjZKMkE&export=download
* Zoom in/out with clicking gesture resp. grabbing + clicking

Version 0.2 with test gestures (DTW algorithm)<br>
https://docs.google.com/uc?id=0B4wzNBjPPPQcNWJjQWdqbFo5cmc&export=download


##  How to run
Download and unzip the latest release, run the file GRT_Predict.exe while your Kinect is connected. Note that this program will only run on Windows operating systems. The binaries are compiled for 32-bit compatible machines.

If you use Microsoft Kinect for windows, you will have to install an additional driver (SDK):
http://www.microsoft.com/en-us/kinectforwindowsdev/Downloads.aspx


To Initialize hands, wave your right hand first, then wave your left hand. The hands might also get initialized automatically, when the body tracker is recognizing you.

If your hands are not recognized properly, put them down and wait for 15 seconds or so. You may also leave the area observed by the Kinect. Then repeat the procedure. You may also adjust the orientation of the Kinect and try the application in different surroundings and under different light conditions. The users distance to the Kinect should be at least 1.5 - 2 meter.

### Gestures, Poses and Functionality
1. grab with left hand (grab gesture) --> left mouse pressed
2. release left hand (release gesture) --> left mouse release
3. click with any hand (push your hand/arm/fingertips forward) --> simple mouse click (left mouse button)
4. grab with left hand and click with the other hand --> double click (left mouse button)
5. Cross your arms --> Triggers Escape-key
6. Put both hand to your right --> Triggers a tab
7. Put both hand to your left --> Triggers a back tab

<b>How to pan:</b> grab with your left hand, then pan with your right hand whereas your left hand stays still<br>
<b>How to zoom in:</b> Hold both hands upon your head<br>
<b>How to zoom out:</b> spread both your arms to your left and to your right <br>

**Shortcuts for lost and found hands:** <br>
*   ctrl + shift + F1: found right hand
*   ctrl + shift + , (comma): lost right hand
*   ctrl + shift + l is now: lost left hand
*   ctrl + shift + k is now: found left hand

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


## Architecture

![Component diagram](https://raw.github.com/MatthiasHinz/Gesture_Recognizer_of0.8_Nite2_Openni2_x86/master/Gesture_recognizer_components.png)

## Final report

Students of the related master-level course were assigned to document their work. The final report written by Matthias Hinz, the creator of this work, is available here:

* [Final project report by Matthias Hinz (PDF-Document, Fep 2014)](https://github.com/MatthiasHinz/Gesture_Recognizer_of0.8_Nite2_Openni2_x86/blob/master/Hinz_final%20report_IWGI_Feb2014.pdf?raw=true)

## References and resources
This projects is primary based on the following libraries and toolkits:

**OpenNI SDK** 
* http://www.openni.org/ 
* http://www.openni.org/academic/

**PrimeSense NiTE library**
* http://www.openni.org/files/nite/

**PrimeSense Grab Detector**
* http://www.openni.org/files/grab-detector/

**Gesture Recognition Toolkit (GRT) from Nick Gillian**
* Website: http://www.nickgillian.com/
* Publications: http://www.nickgillian.com/publications/
* Tutorials: http://www.nickgillian.com/wiki/pmwiki.php/GRT/Tutorials

**OpenFrameworks Toolkit**
* http://www.openframeworks.cc/

