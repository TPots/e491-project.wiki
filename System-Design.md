![image](https://user-images.githubusercontent.com/24803574/162171118-d2fa87fe-18b1-4fe7-a3fa-8fcc933806cc.png)

## Simulator
Unfortunately, as of version 1.4.1, the Azure Kinect SDK for .NET does **not** contain recording or playback functionality. Due to all other project code using C#, rather than trying to implement the simulator in C or C++, we opted to use a third-party .NET library that contains the complete Azure Kinect functionality.

The repository for the library can be found here: [k4a.net](https://github.com/bibigone/k4a.net)

## Limitations and Future Work

- Future versions of the project could be updated to accept a variety of peripherals in place of the Azure Kinect, as long as the ZMQ package formatting is correct