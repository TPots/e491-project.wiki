# Supporting a New Tracker Device 
To implement a server for a new tracker device, the following requirements must be met:

## Requirements
* Tracker server must ZMQ publisher protocol. See [ ZMQ Advanced Pub-Sub Patterns](https://zguide.zeromq.org/docs/chapter5/) for more details
* A tracker device must track user eye (right, left or midpoint) position
* The data must be published to localhost on port 12345
### Data Format
* The data is serialized into a JSON String containing user eye position and rotation (quaternion). Here is an example JSON Message: 
```{"pos":{"x":-151.277161,"y":-360.512054,"z":519.8081},"quat":{"w":0.298143238,"x":0.0766123,"y":0.943669438,"z":-0.121363983}}```
## Example Tracking Server
See the provided [KinectZMQ](https://github.com/TPots/e491-project/tree/main/Tracker/KinectZMQ) server as an example of Tracker Server. This server was created for the Azure Kinet Device.