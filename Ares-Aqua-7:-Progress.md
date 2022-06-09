# 8/06/2022
* two mobile nodes can now simultaneously communicate with single base station
  * receive warnings when both mobile nodes are close to the base as messages are rebounding off each other and the base is trying to analyse the same 
    message many many times (doesnt effect data but might be making everything slower?)
* reduced size of mobile packet so can transmit faster now
* acquire knn training data
* TODO
  * ~~test if two mobile nodes can communicate through the static relays to the base without errors~~ _8/06/2022_

# 7/06/2022
* static nodes can now communicate rssi data to nearby mobile nodes
  * TTL of packet is 1, so that the mobile nodes only receive the packet if they are directly in range of static nodes
* began testing at building GP south (setting up exact node locations and beginning to receive training data)
* plot positions of ibeacons/statics nodes on the python map plot and start initial localisation tests
# 6/06/2022
* Python calculates position of mobile using variable number (3-5) rssi values
# 5/06/2022
* tweaked communication between mobile to base
  * mobile now transmits one large packet instead of a few small packets
  * packet contains the strongest 5 signals
  * `bt_mesh_suspend()` and `bt_mesh_resume()` do not like being called continuously and it takes time for them to finish
    * huge delay (1500ms) required after publishing data and before calling `bt_mesh_suspend()` as getting internal errors otherwise
    * might scan for a longer duration and get the average but then real-time tracking effectiveness is reduced
* apart from above, reading advertisements is working well
* Python adjusted to interpret messages from base
# 4/06/2022
* Mobile node is now able to read rssi data from iBeacons (outside of mesh network)
  * mesh network and scan functionality both use same advertising method
    * have to disable mesh on mobile to scan iBeacon rssi data then re-enable mesh to transmit data back to base node
    * receiving some errors on mobile side when transmitting data but base node still receives correct rssi data
* TODO
  * ~~test transmitting at faster rate from mobile to base~~ 7/06/2022
  * ~~increase number of bytes per mesh packet (might increase efficiency)~~ 7/06/2022
  * ~~read advertisement data from beacons (outside of mesh network)~~ _4/06/2022_

# 3/06/2022
* Mobile Transmits properly formatted RSSI data (faked) to base node
  * Should be able to easily communicate between base and mobile (same idea)
  * Zero losses when mobile communicates RSSI data directly to base node every 100ms
* build options for mobile node and relay node IDs
* Adjust python gui to show building layout and multiple positions on layout 
* TODO
  * ~~Need to test if static node relays data properly when communicating with lots of data~~ _7/06/2022_


# 01/06/2022
* Major Progress with BLE mesh
  * Communication between static/base nodes to mobile node works 
    * Static relays work
* Devices are properly provisioned with passkeys using the nrf mesh mobile application
  * Passkeys are automatically created and are printed to serial (once device is a part of the mesh, provisioning is no longer required)

# 23/05/2022
 Finished Wiki Page

# TODO: Embedded
* ~~communicate between mobile to base~~ _3/06/2022_
* communicate between base to mobile
* ~~set up multiple mobile nodes~~ _8/06/2022_
* ~~test communication with multiple static nodes~~ _7/06/2022
* ~~read advertisement data from beacons (outside of mesh network)~~ _4/06/2022_
* ~~print formatted data to serial on base node for PC software analysis~~ 7/06/2022
