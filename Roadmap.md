# Open Source Linux Driver Roadmap

* IMU Data (same as DK1)
  * https://github.com/OpenHMD/OpenHMD
* Camera Capture
  * https://github.com/pH5/ouvrt
* LED Initialization
  * https://github.com/pH5/ouvrt
* LED Geometry
  * https://github.com/jherico/OculusRiftHacking/tree/master/RiftHacking-0.1
* IN PROGRESS: LED Tracking/Decoding
  * http://doc-ok.org/?p=1124
  * (Done but not relased)
* IN PROGRESS: Pose Estimation
  * https://twitter.com/okreylos/status/522221887238066176
  * See also: https://github.com/jherico/OculusRiftHacking/wiki/Pose-Estimation
* TODO: Sensor Fusion
  * https://github.com/jherico/OculusRiftHacking/wiki/Sensor-Fusion

Production drivers:
* Single daemon incorporating code? w/ JSON and binary (msgpack? capnproto? zmq?) endpoints/interface
* Static compilation of CV/math dependencies?
* Install scripts for Debian/Ubuntu/Fedora?