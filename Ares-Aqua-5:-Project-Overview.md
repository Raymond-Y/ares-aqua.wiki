# Ares-Aqua-5.1: Project Scenario and Description
In this project, up to two users will be holding a mobile node (thingy52) and walking around a section of the GP south building (UQ building 78). Beacons that advertise in intervals of 100ms will be placed around level 2 of the building with static nodes being placed in the hallway so as to always have a connection with a base node while being inside in a room.

![static_mobile_node_placement](https://github.com/Raymond-Y/ares-aqua/blob/c228b1be5c7c67ce031251e0747aad8b00ad23d9/milestone/diagrams/static_mobile_node_placement.png)

This project requires practical 2 to be extended to allow tracking of the 2 users within the 2nd level of the GP south building (building 78). In accordance with recommended Queensland health guidelines, when users are too close together, users must be warned. Exceptions for these warnings must be implemented, in cases such as when the two users are from the same household.

# Ares-Aqua-5.2: KPI - Key Performance Indicators

## 1. Implementation of bluetooth mesh network to allow data transmission between mobile and base
Due to the large area in which users can be, there are situations where the base is located too far away from the mobile node for a direct connection to be formed. This kpi involves the implementation of a bluetooth mesh network containing the static nodes, the base and the mobile nodes which ensures that data can be transferred from the mobile nodes to the base. Due to strategic placement of static nodes spread out along the tested area, it is ensured that the base will always be able to connect with the nearest static node. 
Initially, the mobile node will read surrounding ibeacon and static node advertised rssi values. Then these readings along with the mobile node’s motion info will be transmitted from the mobile through the mesh network until it reaches the base node. If the base node has already received data with the same packet ID then it will discard it. 
In this respect, this project can be considered successful if the base is able to receive data at all locations within the specified area in building 78. Both RSSI info and motion info will be transferred successfully.

## 2. Localisation of the two mobile nodes
This KPI requires a python program to be developed which attempts to track the location 
of the two mobile nodes. One localisation system will be developed which requires the rssi values of static nodes and ibeacons surrounding the mobile node to be transferred to the base. Using these values along with the known static coordinates of these ibeacons and static nodes, the least square equation must be solved to estimate the location of the mobile nodes.
Then, this estimation will be fused together with the received acceleration data using a Kalman filter to produce more accurate predicted mobile node locations.
The positions of both mobile nodes will be displayed on a python GUI in real time.  Due to the limited number of sensors used, this KPI can be considered successful if the predicted positions are accurate within 3-4 metres. 

## 3. Social distancing feature implementation
For this KPI, it requires the implementation of a warning system to alert users when they are too close and not social distancing properly. Although the recommended social distance length is 1.5m, due to the limitations of the amount of sensors which limit the localisation estimations to around 3-4m, this range will be used instead. 

One of the exceptions to these warnings are when the two users are of the same household. One way of implementing household type is using the mobile node’s led. The led on the mobile node can be red, green and blue along with different combinations of these colours. However, this is still only limited to around 7 colours. The led colour will indicate the specific family that the user belongs to and can be changed easily by pressing the button on the mobile node. If the colours on the mobile node are the same for two users, then even when the users are too close, the warning will not be sent. 
The led will be constant when the users are not within the 3-4m radius. When the users are too close, the leds will flash rapidly as a warning.

## 4. Web Dashboard
For this KPI, the base unit must be able to upload received RSSI and motion data in real time to the web dashboard. This KPI also requires a sufficient amount of data to be uploaded, which can be used for training. 

## 5. Machine Learning - KNN
For this KPI, the machine learning KNN algorithm must be applied such that the localisation system which utilises RSSI values will have improved accuracy. 
KNN should improve localisation accuracy to ~2m

# Ares-Aqua-5.3: System Overview
## Embedded System Architecture

### System Block Diagram
![system_block_diagram](https://github.com/Raymond-Y/ares-aqua/blob/ac04af0e5a12d92fc89eb66e62e7661cd0f1c5c9/milestone/diagrams/system_block_diagram.png)

### MOTE Flowchart Diagram
![mobile_node_flowchart](https://github.com/Raymond-Y/ares-aqua/blob/ac04af0e5a12d92fc89eb66e62e7661cd0f1c5c9/milestone/diagrams/mobile_node_flowchart.png) 

### Base Node Flowchart Diagram
![base_node_flowchart](https://github.com/Raymond-Y/ares-aqua/blob/ac04af0e5a12d92fc89eb66e62e7661cd0f1c5c9/milestone/diagrams/base_node_flowchart.png)

## PC Software Flow Charts
### Python Processing Program
![pc_general_flowchart](https://github.com/Raymond-Y/ares-aqua/blob/ac04af0e5a12d92fc89eb66e62e7661cd0f1c5c9/milestone/diagrams/pc_general_flowchart.png)

### Python Data Threads
![pc_threads_flowchart](https://github.com/Raymond-Y/ares-aqua/blob/ac04af0e5a12d92fc89eb66e62e7661cd0f1c5c9/milestone/diagrams/pc_threads_flowchart.png)

# Ares-Aqua-5.4: Sensor Integration

Inertial Measurement Unit (IMU) sensor will be used on the thingy52 to measure acceleration and heading information. This in combination with the RSSI data received from beacons and static nodes will be transmitted through the bluetooth mesh to the base node to be analysed by the PC software using a kalman filter.

The thingy52 will read the acceleration and heading information data every 50ms through a non-blocking thread.

The thingy52 will also scan for advertisements with a 100ms interval and a 100ms window, this is because the iBeacons and Static Nodes will both be transmitting every 100ms and this minimises the chance of missing an advertisement packet.

![sensor_integration_diagram](https://github.com/Raymond-Y/ares-aqua/blob/ac04af0e5a12d92fc89eb66e62e7661cd0f1c5c9/milestone/diagrams/sensor_integration_diagram.png)

# Ares-Aqua-5.5: Wireless Network Communication

The network topology used is mainly a bluetooth mesh network which contains the base, the static nodes and the mobile nodes. This mesh network is used such that no matter the location of the mobile nodes and the base, the base will always be able to receive data from the mobile nodes. The static nodes are placed in positions such that the mobile will always be able to transfer to at least one static node. The static nodes are placed such that they will always be able to reach at least one other static node. The Base should be positioned so as to always be able to reach at least one static node. 
When the static nodes receive sensor readings from the mobile nodes, if this particular static node is directly connected to the base, it will pass the readings to the base. Otherwise, it will continue to transfer the readings to other static nodes via bluetooth mesh until it reaches the static node with the connection to the base. 

## _Mobile to Mesh Messaging Protocol_

Data size will depend on the number of beacon advertisements successfully delivered to the mobile node. In the example below, there will be 4 sets of beacon ID and beacon RSSI values and a data size of 8 bytes.

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-7c37ac31-7fff-7aac-7b7c-77601fe231d2"><div dir="ltr" style="margin-left:0pt;" align="left">

preamble | sender ID | receiver ID | data size (bytes) | data | packet id (counter)
-- | -- | -- | -- | -- | --
1 byte (0xAA) | 1 byte | 1 byte | 1 byte | variable | 1 byte

</div></b><!--EndFragment-->
</body>
</html>

### Data Structure Example 

![example_mobile_node_message](https://github.com/Raymond-Y/ares-aqua/blob/ac04af0e5a12d92fc89eb66e62e7661cd0f1c5c9/milestone/diagrams/example_mobile_node_message.png)

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-73d69442-7fff-90a5-1bad-7fb30e171727"><div dir="ltr" style="margin-left:0pt;" align="left">

beacon ID | beacon RSSI | … | accel x | accel y | accel z | heading information
-- | -- | -- | -- | -- | -- | --
1 byte | 1 byte | depends on number of beacons | 2 bytes | 2 bytes | 2 bytes | 1 byte (1.4 degree increments)

</div></b><!--EndFragment-->
</body>
</html>

## Base to Mesh Messaging Protocol

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-c8a6f29c-7fff-0f00-28f4-6261f1a00cb8"><div dir="ltr" style="margin-left:0pt;" align="left">

preamble | sender ID | receiver ID | proximity warning (ON - 0x01 or OFF - 0x00)
-- | -- | -- | --
1 byte (0xBB) | 1 byte | 1 byte | 1 byte

</div></b><!--EndFragment-->
</body>
</html>

Information passed from the base to the python processing program will be in JSON format as outlined in the message protocol diagram below. 

## _Top View Messaging Protocol_

The below diagram shows the overview of how messages will and data will be transmitted across the network

![top_view_messaging_topology](https://github.com/Raymond-Y/ares-aqua/blob/ac04af0e5a12d92fc89eb66e62e7661cd0f1c5c9/milestone/diagrams/top_view_messaging_topology.png)

## _Base to PC (JSON Format)_

Output format : ‘{“Device_ID”: “Device_ID_val”, [Data] }’
* Device_Id_val -> indicates value of device
  * Ibeacons A-L will have a letter value of “A” to “L”
  * Static Nodes will have a value of  “Z” to “W”
  * Mobile Nodes will have a value of ‘1’ or ‘2’
* [Data] – Varies depending if it is a iBeacon/Static Node or a mobile node
  * For ibeacons/Static nodes,  data format : ‘ “rssi”: “rssi_val” ’
  * For mobile nodes, data format: ‘ “xaccel”: “xaccel_val”, “yaccel”: “yaccel_val”, “zaccel”: “zaccel_val”, “heading”: “heading_val” ’  

# Ares-Aqua-5.6: Algorithm Schemes

## Multilateration and Least Squares Approximation
Multilateration and least squares equation used to determine position of mobile node based on rssi data
* Originally -> set error to 0

![Multilateration_img_1](https://github.com/Raymond-Y/ares-aqua/blob/ac04af0e5a12d92fc89eb66e62e7661cd0f1c5c9/milestone/diagrams/Multilateration_img_1.JPG)

* Rearrange equation to linear format

![Multilateration_img_2](https://github.com/Raymond-Y/ares-aqua/blob/ac04af0e5a12d92fc89eb66e62e7661cd0f1c5c9/milestone/diagrams/Multilateration_img_2.JPG)

* Form system of equations 

![Multilateration_img_3](https://github.com/Raymond-Y/ares-aqua/blob/ac04af0e5a12d92fc89eb66e62e7661cd0f1c5c9/milestone/diagrams/Multilateration_img_3.JPG)

* In these equations, k will be 16 as there are 12 ibeacons and 4 static nodes
* 1-12 are for ibeacons and 13-16 for static nodes
* The x/y values are the x/y coordinate values of the locations of the ibeacons/static nodes
* x0/y0 is the estimated x/y coordinate location of the mobile node
* ‘r’ - are the RSSI values received from the ibeacons/static nodes
* Then use least square equations to solve it

![Multilateration_img_4](https://github.com/Raymond-Y/ares-aqua/blob/ac04af0e5a12d92fc89eb66e62e7661cd0f1c5c9/milestone/diagrams/Multilateration_img_4.JPG)

* Info referenced from CSSE4011_lec6

## K-Nearest Neighbour (KNN)

* KNN will be used to improve the accuracy of localisation using RSSI values

* Inputs required:
  * RSSI training data
  * Distance metric for distances between data points
  * K value -> number of nearest neighbours
* Steps to execute KNN
  * Obtain new data point
  * Find the distances between new data point and all t## he previous training data points
  * Find and rank the top/closest k nearest neighbours
  * Majority vote
* Info referenced from CSSE4011_lec7

## Kalman Filter

### Predict Step

![predict_step](https://github.com/Raymond-Y/ares-aqua/blob/06f393811e7c673d79cd7a428bbb702f05f9ec7b/milestone/diagrams/predict_step.png)

* The first step is the predict step, which produces an estimate of the current system state using `Fk(the state-transition matrix)`, `Xk(the relevant system state variables)` and `wk(the process noise)`
* `Bk(the control-input model)` and `Uk(the controlling input)` are optional additional factors that are sometimes included in the estimation

### Update Step

![update_step](https://github.com/Raymond-Y/ares-aqua/blob/06f393811e7c673d79cd7a428bbb702f05f9ec7b/milestone/diagrams/update_step.png)

* The second step is the update step, which occurs after the next measurement occurs. Here, the initial estimate is updated while factoring in `Hk(the observation model which maps the state to measurements)` and `Vk(the observation noise)`
* The Blending factor K, which indicates how accurate we believe the measurements and predictions are, is also used to create a better weighted estimate
