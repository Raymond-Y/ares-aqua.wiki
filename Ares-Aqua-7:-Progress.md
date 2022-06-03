# 3/06/2022
## Mobile Transmits properly formatted RSSI data (faked) to base node
* Should be able to easily communicate between base and mobile (same idea)
* Zero losses when mobile communicates RSSI data directly to base node every 100ms
## build options for mobile node and relay node IDs

### TODO: Checklist
* ~~communicate between mobile to base~~ 
  * Need to test if static node relays data properly when communicating with lots of data


# 01/06/2022
## Major Progress with BLE mesh
* Communication between static/base nodes to mobile node works 
  * Static relays work
* Devices are properly provisioned with passkeys using the nrf mesh mobile application
  * Passkeys are automatically created and are printed to serial (once device is a part of the mesh, provisioning is no longer required)

# 23/05/2022
 Finished Wiki Page

# TODO: Embedded
* communicate between mobile to base _3/06/2022_
* communicate between base to mobile
* set up multiple mobile nodes
* test communication with multiple static nodes
* read advertisement data from beacons (outside of mesh network)
* print formatted data to serial on base node for PC software analysis
