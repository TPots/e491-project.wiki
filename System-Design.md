# GRoTTo System Diagram
![image](https://user-images.githubusercontent.com/24803574/162171118-d2fa87fe-18b1-4fe7-a3fa-8fcc933806cc.png | width=100)
GRoTTo is designed in accordance to three key design principles: simplicity, modularity and scalability. The system decouples tracker and CAVE design and utilizes ZMQ to develop a simple yet effective protocol to stream sensor data into the Unity CAVE Environment.  
## Key Features
- Tracker and CAVE System decoupling using ZMQ: 
    - Tracker server and CAVE can be developed independently 
    - Tracker can we swapped by a simulator with ease
    - New Tracker devices can be supported with ease

- Multithreaded User Tracker:
    - Allows fetching user position and orientation without increasing application latency  
    - GRoTTo can be integrated into demanding projects without dropping FPS or introducing lag

- Scriptable Object Design Framework:
    - Single Source of Truth
    - Generate, save, calibrate and save CAVE system with ease

## Unity Key Scripts
The following diagrams describes the object hierarchy a GRoTTo Cave implements. The key functionality of these objects is described below.  
![KeyScripts](https://user-images.githubusercontent.com/24803574/162176643-2ab55a61-1ef8-4204-9370-9e8e83a8ae40.png)

| Script | Description |
| ---- | ---- |
| CaveSetupWindow | Custom Unity editor used to modify CaveSetupTemplate object |
| CaveSetupTemplate | Scriptable Unity Object which holds various CAVE properties such as number of displays, display orientations, root position/rotation etc. |
| CaveSetup | GameObject constructed automatically when generating a new cave. Draws CaveSetup in Editor for user to view and acts as a parent object for CaveDisplays, CaveUser and CaveCameras. |
| CaveDisplay | Unity representation of a physical display. Each display has a position, rotation, width and height. |
| CaveUser | Unity representation of a user. Its position and orientation is updated by the UserTracker Script.|
| UserTracker | ZMQClient for receiving user tracker data. This script launches a separate thread for the ZMQ subscriber to get reliable and efficient streaming of user position and rotation. |



## Simulator
Unfortunately, as of version 1.4.1, the Azure Kinect SDK for .NET does **not** contain recording or playback functionality. Due to all other project code using C#, rather than trying to implement the simulator in C or C++, we opted to use a third-party .NET library that contains the complete Azure Kinect functionality.

The repository for the library can be found here: [k4a.net](https://github.com/bibigone/k4a.net)

## Limitations and Future Work
- Future versions of the project could be updated to accept a variety of peripherals in place of the Azure Kinect, as long as the ZMQ package formatting is correct
- Allow using multiple trackers to track user eye position. Multiple trackers can help increase the operation region of the CAVE and allow for more accurate user eye pose estimation
- Allow multiple clusters of machines to process demanding workloads. Currently, GRoTTo only supports single machine environments, but it can be extended to use multiple machines to synchronize and render high resolution scenes.