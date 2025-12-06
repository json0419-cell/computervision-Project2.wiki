# Section 1: Execution Instructions

## Step 1: Download and unzip

Go to the repo and select [Download Zip](https://github.com/json0419-cell/computervision-Project2/archive/refs/heads/main.zip).

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/fig1.png" width=350/>

Or get our apk through this link: [monilefoodfreshness](https://drive.google.com/file/d/1woNwDc1fEUlE3t-PN80KemUIoJoi2xxo/view?usp=drive_link)

<img width="218" height="21" alt="Screenshot 2025-12-05 at 7 15 17 PM" src="https://github.com/user-attachments/assets/1541018e-bab2-45b1-8ecb-abe919d62480" />

(Screenshot 1.1)

## Step 2: Unzip the file

Unzip with your unarchiver of choice into a folder of the same name. This can be in a “temp” directory or anywhere else. In these instructions, I have placed the folder in “Downloads”.

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/fig2.png" width=350/>

## Step 3: Check directory structure. 

The resulting directory structure looks like this:

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/fig3.png" width=350/>

(screenshot 1.2 = directory view of "temp" directory you unzipped file to showing the unzipped files and directory structures.)

## Step 4: Open the project

In Android Studio, open the project, selecting the unzipped folder.

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/fig4.png" width=650/>

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/fig5.png" width=650/>

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/fig7.png" width=650/>

(screenshot 1.3 = Android Studio running where you have opened up project file in "temp" directory.)

## Step 5: Edit local.properties to point to the Android SDK on your computer. 

Here is an example of what Mac OS looks like:

sdk.dir=/Users/sambartleman/Library/Android/sdk/

On Windows this might look like:

sdk.dir=C\:\\Users\\brans\\AppData\\Local\\Android\\Sdk

## Step 6: Build and Run

You should now be able to set the build target to “app” and select the target you wish, either an emulator or local device. Clicking the green run button in Android Studio will launch the app. (Note you may also need to sync gradle in order to build dependencies.) 

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/fig6.png" width=350/>

(screenshot 1.4 = running the application - show screenshot of it running. If I must do something beyond simply hitting the "run" button, you need to give screenshots and step by step instructions.)

# Section 2: Code Description
A section describing how code is structured and the state of how it works. Give a description for each filename listed.

## High Level Details
The main logic is under ```app```. The ```res``` folder contains all the android UI markup and is auto-generated. The kotlin code under ```app``` controls the interaction between the UI, camera(s), and remote models. The ```camera``` folder is for the camera on the android device and the ```ircamera``` folder has the logic for the remote camera. ```ResultActivity``` is the resulting view which shows detected items and their freshness calculation. 

### App Flow Overview
  - Launch
    - `MainActivity` starts when the app opens.
    - User chooses between:
      - Local Camera Path → `LocalCameraActivity`
      - IR / Robot Camera Path → `RobotPickerActivity` → `RosCameraActivity`
  - Local Camera Path
    - `LocalCameraActivity` hosts `CameraFragment` (CameraX preview and image analysis).
    - Camera frames are sent to ML code in the `ml/` package.
    - ML returns detected foods, bounding boxes, and freshness estimates.
    - Code in the `tracking/` package smooths detections across frames.
    - `OverlayView` draws bounding boxes, labels, and freshness information on top of the preview.
    - When the user finishes or confirms, the app navigates to `LocalCameraResultActivity` to show final results.
  - IR / Robot Camera Path
    - `RobotPickerActivity` lets the user select or configure an IR camera source.
    - `RosCameraActivity` connects to ROS via `RosBridgeClient` (rosbridge WebSocket).
    - IR camera frames are received from ROS topics.
    - Frames are analyzed either locally or via a backend using `ApiClient`.
    - The IR feed is displayed to the user.
    - After processing, the app navigates to `IRCameraResultActivity`, which:
      - Shows the IR image using `BoundingBoxImageView`.
      - Displays a list of detected foods using `FoodAdapter`.
      - Shows freshness / confidence information for each item.

## Explanation of files 
- ```app``` Android application module containing the MobileFoodFreshness app code, resources, and manifest.
  - ```camera``` Main folder for local on-device camera interactions.
    - ```CameraFragment.kt``` Handles camera preview lifecycle, frame capture, and related UI logic.
    - ```DottedSquareView.kt``` Draws a dotted square overlay to guide users on the capture region.
  - ```ircamera``` Folder for remote IR (infrared) camera communication and UI flows.
    - ```ApiClient.kt``` Manages HTTP/WebSocket communication with the remote IR camera backend.
    - ```BoundingBoxImageView.kt``` ImageView subclass that renders detection bounding boxes over IR images.
    - ```FoodAdapter.kt``` Recycler adapter that lists food detection results or selectable items.
    - ```IRCameraResultActivity.kt``` Displays classification/detection results from the IR camera.
    - ```RobotPickerActivity.kt``` UI flow for selecting a robot or camera source.
    - ```RosBridgeClient.kt``` WebSocket ROS bridge client enabling communication with ROS topics/services.
    - ```RosCameraActivity.kt``` Activity that streams IR camera data via ROS and displays frames,receive the image from both cameras and post images to our backend.
  - ```ui``` UI-related views and activities not tied to camera internals.
    - ```OverlayView.kt``` Custom view that draws overlay graphics above camera or result content.
  - ```util``` General-purpose utility classes shared across modules.
    - ```Types.kt``` Contains common data classes and type definitions used throughout the app.
  - ```LocalCameraActivity.kt``` Code for the local camera part of the app, running on an android device. 
  - ```MainActivity.kt``` Code for the remote IR camera part of the app, capturing images from an external camera.
- ```gradle``` Gradle build system support files for the project.
  - ```wrapper``` Contains Gradle wrapper configuration for consistent builds.
- ```.idea``` Android Studio project metadata and IDE configuration.
- ```.gitignore``` Specifies files and directories to exclude from version control.
- ```README.md``` Main documentation describing project setup and usage.
- ```build.gradle.kts``` Root Gradle build script defining project-wide settings.
- ```fig1.png``` Image asset used in the README for setup illustration.
- ```fig2.png``` Image asset used in the README for configuration steps.
- ```fig3.png``` Image asset used in the README for additional UI/setup visuals.
- ```fig4.png``` Image asset used in the README for project run instructions.
- ```fig5.png``` Image asset showing the app running or demonstrating output.
- ```fig6.png``` Image asset illustrating logs or detection results.
- ```fig7.png``` Image asset showing final successful run or UI screen.
- ```gradle.properties``` Gradle configuration file for JVM and performance settings.
- ```gradlew``` Shell script for invoking the Gradle wrapper on Unix systems.
- ```gradlew.bat``` Batch script for invoking the Gradle wrapper on Windows.
- ```local.properties``` Local machine–specific Android SDK path configuration.
- ```settings.gradle.kts``` Gradle settings script that declares included modules.

### Current State of How Things Work
  - What Works
    - Local camera path:
      - CameraX preview via `CameraFragment`.
      - TFLite inference for detection and freshness estimation (code in `ml/`).
      - Overlay rendering via `OverlayView`.
      - Navigation to `LocalCameraResultActivity` for final results.
    - IR / robot camera path:
      - ROS connection and messaging via `RosBridgeClient`.
      - Real-time IR camera feed in `RosCameraActivity`.
      - Result display using `IRCameraResultActivity`, `BoundingBoxImageView`, and `FoodAdapter`.
    - Overall structure:
      - Separate packages for camera handling, ML, tracking, UI, and networking / ROS.
      - Project builds and runs when Android SDK paths are set correctly.
  - Hardware / Setup Dependencies
    - ROS / robot configuration:
      - IP addresses and ports.
      - ROS topic names.
      - rosbridge server running and reachable.
    - Any backend or IR-specific endpoints used by `ApiClient`.
    - IR-camera features only work when the expected lab or hardware setup is available.
  - Areas That Are Likely Minimal Or Not Fully Polished
    - Error handling:
      - Camera failures and permission issues.
      - ROS / network disconnects.
      - Missing or malformed inference results.
    - User experience:
      - Limited feedback for errors or connectivity problems.
      - Simple flows around granting permissions.
    - Architecture:
      - Most logic is Activity / Fragment based (typical of course projects).
      - Not heavily modularized or unit-tested.

# Section 3: Testing
Screenshots of you running the various stages of the program as detailed here:

## Section 3.1: Starting Application
When the application boots, it asks the user to select a camera. This section will detail the local camera flow.

### Section 3.1a
<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/choosecamera.png" width=350/>

## Section 3.2: Different Interfaces and Results of the Application

Choosing the local camera will trigger the camera view. A dotted square is provided to help the user frame the subject correctly. 
 
<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/bananas.png" width=350/>

## Section 3.2a: Screenshot of Active Image in your Application

When a picture is taken, a loading screen appears as the http endpoint is sent the image and awaits the response. 

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/analyzingbananas.png" width=350/>

## Section 3.2b: Screenshot Showing the Results of Application Running on this Image(s)

The results page shows the captured image, annotated with bounding boxes. The boxes display a confidence score at the top and a freshness rating (0-10) at the bottom. A list of captured items is also displayed. Clicking Back To Camera returns the user to the camera view, and Refresh Results will send the image back to the http endpoint, in case something doesn't look right or the connection didn't work. 

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/bananaresults.png" width=350/>

(```Test Image 1```) 

Items which are less ripe will have lower freshness ratings. 

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/lessripebananas.png" width=350/>

(```Test Image 2```) 

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/overripebananas.png" width=350/>

(```Test Image 3```) 

It's possible to scan many items at once, which is useful when scanning a refrigerator or other more crowded location. 

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/scanningmanyitems.png" width=350/>

(```Test Image 4```) 

Items which are rotten or overripe are detected. 

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/overripeitem.png" width=350/>

(```Test Image 5```) 

Fresh items are detected as well. 

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/freshlemon.png" width=350/>

(```Test Image 6```) 

The following are additional images which we used to test the app. These contain more complicated scenarios, such as the inside of a refrigerator, comparison images with fruits of the same type in various decay, and fruit which is contained in packaging or other occluded situations. 

Detecting fruit through shiny packaging can be a challenge: 

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/grapesthroughpackage.png" width=350/>

(```Test Image 7```) 

Bounding box collision is another challenge: 

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/carrots.png" width=350/>

(```Test Image 8```) 

Detecting rotten fruit gets tougher as the fruit decays - all fruit begins to look the same in the later stages of decay. 

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/tomatoes.png" width=350/>

(```Test Image 9```) 

Multiple fruits in the same scene when they are overlapping can create unique situations. 

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/multipleonchair.png" width=350/>

(```Test Image 10```) 

Taking images of crowded, dirty, and dimly-lit refrigerators is a tough challenge for the model. Here are some examples where the model got some things right, and some things wrong. 

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/complexfridge.png" width=350/>

(```Test Image 11```) 

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/complexfridge2.png" width=350/>

(```Test Image 12```) 

# Section 4: Comments
   
There are a number of bugs and edge cases that the program and model does not deal with well. 

## Bounding Box Collision
There are some cases where bounding boxes will overlap. This is a quirk of Gemini and how the bounding box system works. For the backend, first, we detect all items in the image. Some bounding boxes may overlap. For all overlapping bounding boxes, we first mask the one with higher confidence and try to find another acceptable box for the lower confidence overlap. If no bounding box is found, then we try to find another one for the higher confidence. If still no, then keep them overlay. Sometimes, during the search for another box, an exact overlap is selected. This typically happens when multiple fruits in a scene are very similar and overlap. This is only an issue with the bounding boxes - the actual freshness determination is unaffected. 

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/boundingboxcollision.png" width=350/>

## Labels and Names 
When multiple fruits in a scene have identical names, there is a bug where their freshness ratings can appear identical. This is because the freshness array in the json response returned by the image does not respect the overall ordinal of the items in all other parts of the array. This could be fixed by ensuring the items are in the same order in the json, or by adding an id or by assigning the items unique names. This is only an issue with how the boxes are displayed, and the list will have accurate data returned from the model. This can also previously cause the freshness ratings to swap even when the names are not identical (the issue, illustrated below, is fixed now.) 

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/orangemixup.png" width=350/>

## Wrong Results
As is the major challenge in this problem space, lighting and packaging are serious challenges and can cause wrong results to appear. This is the subject of much research. 

# Section 5: Youtube URL

A live demonstration of the program working and describe what is working, what is not working, and how well it works (accuracy --e.g. 2/10 times, never, 9/10 times whatever): 

- [CS 663 Group 1 Project 2 Demo - Fruit and Produce Freshness Estimation](https://www.youtube.com/watch?v=3cf5Mg0Rd5I)

- [Remote IR Camera Demo](https://youtube.com/shorts/E53AyIxkRPQ?si=EcTsUiXEF4mTC6hJ)
