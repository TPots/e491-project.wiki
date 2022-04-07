# System Design

## Simulator

Unfortunately, as of version 1.4.1, the Azure Kinect SDK for .NET does **not** contain recording or playback functionality. Due to all other project code using C#, rather than trying to implement the simulator in C or C++, we opted to use a third-party .NET library that contains the complete Azure Kinect functionality.

The repository for the library can be found here: [k4a.net](https://github.com/bibigone/k4a.net)

## Design Decisions

## Limitations and Future Work