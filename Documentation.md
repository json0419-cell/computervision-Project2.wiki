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

- ```camera``` Main folder for camera interactions. 
  - ```CameraFragment.kt``` Misc code and logic for the local camera flow. 
  - ```DottedSquareView.kt``` Draws a dotted square on the local camera to make it easier for the user to understand what will be captured.
- ```ircamera```
  - ```ApiClient.kt```
  - ```BoundingBoxImageView.kt```
  - ```IRCameraResultActivity.kt```
  - ```RobotPickerActivity.kt```
  - ```RosBridgeClient.kt```
  - ```RosCameraActivity.kt```
- ```ml```

- ```tracking```

- ```ui```

- ```util```

- ```LocalCameraActivity.kt``` Code for the local camera part of the app, running on an android device. 
- ```MainActivity.kt``` Code for the remote IR camera part of the app, capturing images from an external camera.

# Section 3 Testing:
Screenshots of you running the various stages of the program as detailed here:

    section 3.1: starting application -


    FIGURE HERE
    screenshot 3.1a= showing icon and resulting starting GUI

     

    section 3.2: use step 1

      You will have sections showing you using different interfaces and results of the application.
    FIGURE HERE
    screenshot 3.2a = screen shot of active image in your application

    FIGURE HERE
    screenshot 3.2b = screen shot showing the results of application running on this image(s)


    Section 4 Comments
    Optional any comments you have regarding your code (necessary if you code is not working, you need to tell me in detail what the problem is or what is missing)

    Section 5 YOUTUBE URL - URL to YouTube video: and it must go over a LIVE demonstration of the program working and describe what is working, what is not working, and how well it works (accuracy --e.g. 2/10 times, never, 9/10 times whatever)
