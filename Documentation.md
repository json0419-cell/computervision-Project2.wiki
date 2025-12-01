# Section 1 Execution Instructions:

TODO:
screenshot 1.1 = screen shot of your files uploaded to Project 1 turn in folder on canvas

## Step 1: Download and unzip

Go to the repo and select Download Zip.

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/fig1.png" style="width: 50%; height: 50%"/>

## Step 2: Unzip the file

Unzip with your unarchiver of choice into a folder of the same name. This can be in a “temp” directory or anywhere else. In these instructions, I have placed the folder in “Downloads”.

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/fig2.png" style="width: 50%; height: 50%"/>

## Step 3: Check directory structure. 

The resulting directory structure looks like this:

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/fig3.png" style="width: 50%; height: 50%"/>

(screenshot 1.2 = directory view of "temp" directory you unzipped file to showing the unziped files and directory structures.)

## Step 4: Open the project

In Android Studio, open the project, selecting the unzipped folder.

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/fig4.png" style="width: 50%; height: 50%"/>
<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/fig5.png" style="width: 50%; height: 50%"/>
<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/fig7.png" style="width: 50%; height: 50%"/>
(screenshot 1.3 = Android Studio running where you have opened up project file in "temp" directory.)

## Step 5: Edit local.properties to point to the Android SDK on your computer. 

Here is an example of what Mac OS looks like:

sdk.dir=/Users/sambartleman/Library/Android/sdk/

On Windows this might look like:

sdk.dir=C\:\\Users\\brans\\AppData\\Local\\Android\\Sdk

## Step 6: Build and Run

You should now be able to set the build target to “app” and select the target you wish, either an emulator or local device. Clicking the green run button in Android Studio will launch the app. (Note you may also need to sync gradle in order to build dependencies.) 

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/fig6.png" style="width: 50%; height: 50%"/>

(screenshot 1.4 = running the application - show screenshot of it running. If I must do something beyond simply hitting the "run" button, you need to give screenshots and step by step instructions.)

# Section 2 Code Description
A section describing how code is structured and the state of how it works. Give a description for each filename listed.

## High Level Details
The main logic is under ```app```. The ```res``` folder contains all the android UI markup and is auto-generated. The kotlin code under ```app``` controls the interaction between the UI, camera(s), and remote models. The ```camera``` folder is for the camera on the android device and the ```ircamera``` folder has the logic for the remote camera. ```ResultActivity``` is the resulting view which shows detected items and their freshness calculation. 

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
    - ```RosCameraActivity.kt``` Activity that streams IR camera data via ROS and displays frames.
  - ```ml``` Machine learning utilities and inference components.
    - ```FreshnessClassifier.kt``` Runs a model that predicts food freshness levels from images.
    - ```YoloDetector.kt``` Performs object detection using a YOLO-based TFLite model.
  - ```tracking``` Modules for tracking detected objects between frames.
    - ```BoxTracker.kt``` Tracks bounding boxes across frames to maintain consistent object identities.
  - ```ui``` UI-related views and activities not tied to camera internals.
    - ```OverlayView.kt``` Custom view that draws overlay graphics above camera or result content.
    - ```ResultActivity.kt``` Displays final processed results, images, and model outputs to the user.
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

# Section 3 Testing
Screenshots of you running the various stages of the program as detailed here:

## Section 3.1: Starting Application
When the application boots, it asks the user to select a camera. This section will detail the local camera flow.

## Section 3.2: Different Interfaces and Results of the Application
 
<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/choosecamera.png" width=250/>

Choosing the local camera will trigger the camera view. A dotted square is provided to help the user frame the subject correctly. 
 
<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/bananas.png" width=250/>

## Section 3.2a: Screenshot of Active Image in your Application

When a picture is taken, a loading screen appears as the http endpoint is sent the image and awaits the response. 

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/analyzingbananas.png" width=250/>

## Section 3.2b: Screenshot Showing the Results of Application Running on this Image(s)

The results page shows the captured image, annotated with bounding boxes. The boxes display a confidence score at the top and a freshness rating (0-10) at the bottom. A list of captured items is also displayed. Clicking Back To Camera returns the user to the camera view, and Refresh Results will send the image back to the http endpoint, in case something doesn't look right or the connection didn't work. 

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/bananaresults.png" width=250/>

Items which are less ripe will have lower freshness ratings. 

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/lessripebananas.png" width=250/>

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/overriperipebananas.png" width=250/>

It's possible to scan many items at once, which is useful when scanning a refrigerator or other more crowded location. 

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/scanningmanyitems.png" width=250/>

Items which are rotten or overripe are detected. 

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/overripeitem.png" width=250/>

Fresh items are detected as well. 

<img src="https://github.com/json0419-cell/computervision-Project2/blob/main/freshlemon.png" width=250/>

# Section 4 Comments
   
At this moment, nothing is broken or not functioning. 

# Section 5 Youtube URL

A live demonstration of the program working and describe what is working, what is not working, and how well it works (accuracy --e.g. 2/10 times, never, 9/10 times whatever)
