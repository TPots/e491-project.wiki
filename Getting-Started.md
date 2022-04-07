## Installation

<img src="https://github.com/TPots/e491-project/blob/main/pictures/github.png" width = "50%" height="50%">

Under the "code" menu on Github download the repository or otherwise clone into a Unity project folder. Open the project in Unity and wait for Unit to load in assets added as part of the repository.

## Setting up a new CAVE 

### Terminology

The following terms are used in the documentation. The terms definitions are as follows:

| Term  | Description |
| --- | --- |
| Root | The game object representing the physical device used to track a user's position. Acts as the origin (0,0,0) for the Unity scripts used for tracking and projection.  |
| Game object | A Unity C# class used to define objects that exist in the editor. |
| Scriptable object | A C# class which defines a configurable asset that can be instantiated by Unity. |
| Setup object | A scriptable object that defines the cave configuration parameters used to instantiate the game objects required by the cave scripts. |
|Prefab| A pre-configured Unity game object. |

### Coordinate System

In order to configure the setup, the following coordinate system is used across all scripts assuming an initial reference of a user standing facing a tracking device.

|Unity Axis Direction| Physical Equivalent |
|---|---|
|X+| Right|
|X-| Left|
|Y+| Up|
|Y-| Down |
|Z+|Forwards|
|Z-|Backwards|

### Template Configuration

The data structure defining the configuration template is encoded in a scriptable object which can be created by right clicking on the asset menu in Unity and selecting "Cave Setup" under the "create" sub-menu. Setup object's are spawned with the default name "new cave setup".

<img src="https://github.com/TPots/e491-project/blob/main/pictures/asset_menu.png" width = "50%" height="50%">

The setup editor can open by either double clicking on the "new setup object" or by clicking the button "Open Editor" under the inspector for the setup object.

<img src="https://github.com/TPots/e491-project/blob/main/pictures/inspector.png" width = "50%" height="50%">

After opening the editor, the following window will open which the setup object can be configured.

<img src="https://github.com/TPots/e491-project/blob/main/pictures/template_pane.png" width = "50%" height="50%">

#### Label

<img src="https://github.com/TPots/e491-project/blob/main/pictures/label.png" width = "50%" height="50%">

The label field controls the name of the Unity game object spawned. Game objects spawned by the cave scripts are tagged with the "cave-<label>" prefix. Note that when spawning the game objects, the script will look for game objects with labels matching "cave-<label>" and delete them before spawning a new game object  

#### Root

<img src="https://github.com/TPots/e491-project/blob/main/pictures/root.png" width = "50%" height="50%">
 
 The root pane contains the fields used to define the coordinates and orientation of the root entity in the Unity world space.
 
| Field | Description |
| --- | --- |
| Position | Defines the XYZ coordinates of the root object in Unity world coordinates. Values are in units of meters. |
| Rotation | Defines the XYZ euler rotations of the root object in Unity world coordinates. Values are in units of degrees.|
| Root Scale | Scales the proportions of the root object in order scale the setup to the proportions of the Unity project being projected |
 
Note that the "Root Scale" parameter is used to define the scale of all objects in the setup object including the display sizes.
 
#### User

<img src="https://github.com/TPots/e491-project/blob/main/pictures/user.png" width = "50%" height="50%">
 
| Field | Description |
| --- | --- |
| Position | Defines the XYZ coordinates of the user object in Unity world coordinates relative to the root object. Values are in units of meters. |
| Rotation | Defines the XYZ euler rotations of the user object in Unity world coordinates relative to the root object. Values are in units of degrees. |
| Enable User Tracking| Enables external user tracking data to be written into the position field of the user object. If left false, the user position is defined by the position entered into the data structure. |

#### Displays

##### Number of displays

<img src="https://github.com/TPots/e491-project/blob/main/pictures/number_of_displays.png" width = "50%" height="50%">
 
The number of displays the setup contains are entered into the field "Number of Displays''. Note that Unity is limited to a maximum of eight displays so the field is capped at eight.

##### Display Configuration

<img src="https://github.com/TPots/e491-project/blob/main/pictures/display.png" width = "50%" height="50%">
 
  As the number of displays changes, the left pane is dynamically updated with buttons for each display defined. Upon selecting a display from the left pane, the configurable parameters are drawn on the right pane.
 
| Field | Description |
| --- | --- |
| Tag | The name of the display. By default displays are tagged with a numeric index value. Tag is used to define the name of the display used in both the editor window and the name of the display game object spawned in unity. |  
| Position | Defines the XYZ coordinates of the display in Unity world coordinates relative to the root object. Values are in units of meters. |
| Rotation | Defines the XYZ euler rotations of the display object in Unity world coordinates relative to the root object. Values are in units of degrees. |
| Display Size| The display size of the currently selected display. The "X" field defines the width of the display. The "Y" field defines the height of the display. Values are in units of meters. |
  | Camera Draw Distance | Defines the draw distance of the Unity rendering camera attached to the display. Value is in units of meters. |
  | Enable Alignment Structures | Enables the alignment structure prefab objects in Unity attached to each of the camera game objects. |

#### Function Buttons

<img src="https://github.com/TPots/e491-project/blob/main/pictures/functions.png" width = "50%" height="50%">
 
  |Field|Description|
  |---|---|
  |Generate Game Object| Sanitizes the Unity project of Unity game objects with the name "cave-<label>" and generates the setup defined by the setup structure.  |
  |Randomize Setup| Generates and writes random values into the display position and rotation fields. Used to quickly generate a configuration where position and rotation is not important. |
 
### Aligning the Configuration with a Physical Setup
 
  To ensure the 3D space is projected correctly onto the displays it's critical that the display coordinates in Unity are equal to the physical display.  To accomplish this we recommend that for each of the displays in the configuration, the following steps are taken:
 
  1. "Enable Alignment Structures" toggled in the display configuration
  2. Stand a distance of one meter normal to the display face.
  3. Eye height equal to the display center.
  4. Change the position of the display in Unity until the alignment structure is correct (examples of alignment offsets are below).
  5. un-select "Enable Alignment Structures" in the display configuration.
 
  Once each of the displays have been calibrated, regenerate the setup using the "Generate Setup Objects" button in the "Cave Setup" editor window.
 
  #### Example of Correct Structure Alignment
 
  <img src="https://github.com/TPots/e491-project/blob/main/pictures/alignment_correct.png" width = "50%" height="50%">
 
  #### Example of Left Misalignment
 
  <img src="https://github.com/TPots/e491-project/blob/main/pictures/alignment_left.png" width = "50%" height="50%">

  #### Example of Right Misalignment

  <img src="https://github.com/TPots/e491-project/blob/main/pictures/alignment_right.png" width = "50%" height="50%">

  #### Example of High Height Misalignment

  <img src="https://github.com/TPots/e491-project/blob/main/pictures/alignment_high.png" width = "50%" height="50%">

  #### Example of Low Height Misalignment

  <img src="https://github.com/TPots/e491-project/blob/main/pictures/alignment_low.png" width = "50%" height="50%">

## Using an Azure Kinect Tracker

## Using Other Tracking Devices 

## Calibration

## Using the Simulator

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

We need to build the application in order to run the simulator. If you already have the `KinectSim.exe` file, skip this step. Otherwise, open `KinectSim/KinectSim.csproj` in Visual Studio and select "Configuration Manager..." in the Build menu. 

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

## Exporting Project