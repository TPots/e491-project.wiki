# Editing Azure Kinect ZMQ Tracker and Simulator 
## Introduction

The **KinectZMQ** application tracks user eye position and publishes data to a ZMQ socket.
* initializes the Kinect sensor and body tracker,
* passes frames from the sensor to the tracker,
* pops results from the tracker:
  * Finds User Eye
  * Serializes Eye Position and Rotation into a JSON object
  * Publishes data to localhost, port 12345 using a ZMQ publisher

The **KinectSim** application simulates a Kinect device and uses a prerecorded video instead of live sensor feed. 


## Using an Azure Kinect Tracker

A ZMQ Server for A has been Provided been provided with our project

To set up the Azure Kinect, please follow the official Microsoft documentation and download the required dependencies: 
- [Azure Kinect SDK](https://docs.microsoft.com/en-us/azure/kinect-dk/set-up-azure-kinect-dk)
- [Azure Kinect Body Tracking SDK](https://docs.microsoft.com/en-us/azure/kinect-dk/body-sdk-setup)

Both the regular SDK and the Body Tracking SDK must be working in order to use GRoTTO.

### Build

If you already have the `KinectZMQ.exe` file and have not made any changes to its source, skip this step. Otherwise, open `KinectZMQ/KinectZMQ.csproj` in Visual Studio and select "Configuration Manager..." in the Build menu. 

Under Configuration, select "Debug" if you would like to test and debug the application, otherwise select "Release" for better performance. Ensure that the Platform is set to x64, as the Body Tracking SDK requires an x64 platform.

[![image](https://user-images.githubusercontent.com/24803574/162161241-25d005be-2143-4490-80eb-0e112102e3f8.png)]

Next, click "Build Solution" or press F7. The output window should show the build has succeeded or is up-to-date. If the build has failed, read the Error List and fix any errors before trying again.

You should now have an executable called `KinectZMQ.exe` in the folder `KinectZMQ\bin\x64\Debug` or `KinectZMQ\bin\x64\Release`, depending on your configuration.

### Run the Simulator

Run `KinectZMQ.exe`. This will open up a new window and begin tracking the users right eye position.
 
**Note:** KinectZMQ will only track one user at a time. If multiple users are in the Kinect's view, the tracker will not send any data. Please ensure there is only one user visible at a time. 
 
## Using the Azure Kinect Simulator

If you would like to use GRoTTO without a Kinect, you can make a recording of the sensor streams and play it back using the simulator to emulate a real-time user. To make a recording, refer to Microsoft's [official documentation](https://docs.microsoft.com/en-us/azure/kinect-dk/record-sensor-streams-file).

### Simulator Options

The simulator can be adjusted and configured to the user's needs by modifying the `KinectSim/KinectPlayback.cs` file. If you are unsure of your setup or the effect of any changes, skip this section and keep the default values.

By default, the Kinect wrapper for live data and the Kinect simulator both use a ZMQ server on port 12345. If you would like to change this, edit the port number on line 27.

In order to use the body tracking data, the `Tracker` object must be passed configuration settings in the form of a `TrackerConfiguration` object. By default, this sets the following:
- `SensorOrientation`: The sensor is right side up (i.e. not flipped on its side or upside down)
- `ProcessingMode`: The tracker will process data using your GPU instead of CPU
- `GpuDeviceID`: The ID of the GPU device is 0 (if it is used)
- `ModelPath`: The tracker will use the default model

If you have multiple GPUs, you may want to modify the `GpuDeviceID` to the ID of your desired GPU. Any other changes can be made as necessary based on your setup.

### Build

If you already have the `KinectSim.exe` file and have not made any changes to either `KinectPlayback.cs` or `ZMQServer.cs`, skip this step. Otherwise, open `KinectSim/KinectSim.csproj` in Visual Studio and select "Configuration Manager..." in the Build menu. 

[[https://github.com/TPots/e491-project/blob/main/pictures/vsmenu_annotated.jpg]]

Under Configuration, select "Debug" if you would like to test and debug the application, otherwise select "Release" for better performance. Ensure that the Platform is set to x64, as the Body Tracking SDK requires an x64 platform.

[[https://github.com/TPots/e491-project/blob/main/pictures/configmanager.jpg]]

Next, click "Build Solution" or press F7. The output window should show the build has succeeded or is up-to-date. If the build has failed, read the Error List and fix any errors before trying again.

You should now have an executable called `KinectSim.exe` in the folder `KinectSim\bin\x64\Debug` or `KinectSim\bin\x64\Release`, depending on your configuration.

### Run the Simulator

Run `KinectSim.exe`. This will open up a new window that will eventually prompt you to enter the name of the recording. Type in the file path - if the recording is located in the same folder as the executable, you can simply type the name of the recording, but otherwise you may have to type in the absolute file path. If the file was successfully found, then the window should indicate "Recording opened for playback". 

Once the window prints "Tracker initialized", the simulator has started running and is broadcasting the recorded data.

[[https://github.com/TPots/e491-project/blob/main/pictures/sim_console.jpg]]

At the end of the recording, the window will print the total elapsed time and the tracking speed in frames per second (FPS). You can then press enter to exit the application.

### Error Logs

The simulator maintains a dated error log that is updated whenever the application is run. To view detailed error messages and previous playback performance, open the `traceErrors.log` file located in the same directory as the executable. Note that the simulator appends to the file, so avoid deleting previous error logs or you risk losing the simulator's history.