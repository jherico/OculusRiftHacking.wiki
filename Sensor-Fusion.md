Oculus
* http://www.oculus.com/blog/category/steve-lavalle/
  * http://www.oculus.com/blog/sensor-fusion-keeping-it-simple/
  * http://www.oculus.com/blog/the-latent-power-of-prediction/
  * http://www.oculus.com/blog/magnetometer/

Research
* http://en.wikipedia.org/wiki/Sensor_fusion
* [Multisensor Data Fusion](http://www.springer.com/cda/content/document/cda_downloaddocument/9783540239574-c2.pdf
) PDF 2008
* [What is the Kalman Filter and How can it be used for Data Fusion?](http://see-out.com/sandramau/doc/Mau05MathKalman.pdf) PDF 2005
* [Sensor Data Fusion Using Kalman Filters](http://www.slideshare.net/antoniomorancardenas/data-fusion-with-kalman-filtering)
* [Open source IMU and AHRS algorithms](http://www.x-io.co.uk/open-source-imu-and-ahrs-algorithms/) - see [also](http://www.x-io.co.uk/category/open-source/x-imu-open-source/)
* [Data Fusion Algorithms for Multiple Inertial Measurement Units](http://www.mdpi.com/1424-8220/11/7/6771) 2011
* [Kalman-Filter-Based Orientation Determination Using Inertial/Magnetic Sensors: Observability Analysis and Performance Evaluation](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3231259/) 2011
* [Magnetometers and Accelerometers and Gyros (oh my?)](https://forum.sparkfun.com/viewtopic.php?f=14&t=24226)
* [Low-Cost IMU Implementation via Sensor Fusion Algorithms in the Arduino Environment](http://digitalcommons.calpoly.edu/cgi/viewcontent.cgi?article=1114&context=aerosp) PDF 2013
* [Multi-rate Sensor Fusion for GPS Navigation Using Kalman Filtering](http://scholar.lib.vt.edu/theses/available/etd-062899-064821/unrestricted/etd.PDF) PDF 1999
* [Navigation with IMU/GPS/Digital Compass with Unscented Kalman Filter](http://www.control.aau.dk/uav/reports/12gr1052/sources/articles/nav_using_imu_gps_compass_unsented.pdf) PDF 2005
* [Improving absolute position estimates of an au- tomotive vehicle using GPS in sensor fusion](http://publications.lib.chalmers.se/records/fulltext/159412.pdf) PDF 2012
* [GPS/IMU Data Fusion using Multisensor Kalman Filtering : Introduction of Contextual Aspects.](http://www.stats.ox.ac.uk/~caron/Publications/J_Information_Fusion_2004.pdf) PDF 2004
* [Fusion Filter Algorithm Enhancements For a MEMS GPS/IMU](http://www.moog-crossbow.com/Literature/Application_Notes_Papers/Fusion_Filter_Algorithm_Enhancements_for_a_MEMS_GPS-IMU.pdf)
* http://stackoverflow.com/questions/15006684/position-sensor-fusion-code
* https://developer.oculusvr.com/forums/viewtopic.php?f=20&t=60
* https://www.youtube.com/watch?v=C7JQ7Rpwn2k

Existing Products
* http://www.x-io.co.uk/
* [FreeIMU](http://www.varesano.net/projects/hardware/FreeIMU)
* http://www.analog.com/en/mems-sensors/mems-inertial-measurement-units/adis16485/products/06-25-12-10-DoF-MEMS-IMU-Incorporates-Sensor-Fusio/press.html
* http://www.roadtovr.com/posittron-diy-oculus-rift-positional-tracking-virtual-reality/3/

Naive Approach
* Store Raw Data
  * X second buffer (or last X)
  * Velocity, Acceleration, Position
* Latency 
  * USB/HID for IMU data
  * OpenCV->Blob
  * w/ error +/-
* Projected Data
* Drift correction/checkpointing (see ntp approach?)

* frame smoothing
* jitter removal
* impulse accounted predictions