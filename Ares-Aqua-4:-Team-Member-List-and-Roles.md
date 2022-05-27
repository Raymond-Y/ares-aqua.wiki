# Raymond Yu - PC software and Machine Learning

In this project, Raymond will be responsible for handling the python processing of data received from the base station. Raymond will read RSSI values and determine the location of the mobile nodes via the least square equation. Raymond must also use a Kalman filter to develop a localisation system which combines the RSSI data and the acceleration sensor info. The predicted locations for both mobile nodes must be shown on a live updating GUI. Sensor data received must also be uploaded to a web dashboard interface such as InfluxDB. This sensor data will be used as training data used by the KNN machine learning algorithm to improve the accuracy of localisation. If the estimated locations of the nodes are too close, Raymond must send an alert to the base. 
 
<img src="https://github.com/Raymond-Y/ares-aqua/blob/main/milestone/diagrams/team_photo_1.JPG" width="100">

# Zak Burke - Firmware and Embedded Devices

Zak is responsible for programming the static, mobile and base nodes using BLE mesh. This mesh will allow the mobile node sensor readings to be transferred to the base no matter where the base is located within the building. Zak will also be implementing the IMU sensor unit which will measure speed and heading information and transmit this back to the base node for greater accuracy. Finally, Zak will be analysing the data sent back after processing to alert users when they are too close to each other for social distancing purposes.

<img src="https://github.com/Raymond-Y/ares-aqua/blob/main/milestone/diagrams/zak_photo.jpg" width="100">