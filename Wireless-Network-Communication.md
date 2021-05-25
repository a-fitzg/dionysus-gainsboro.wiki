# Overview
This project uses bluetooth advertising-based communication to send packets between nodes. The static nodes advertise to the mobile nodes (with ultrasonic if that node supports it). The mobile nodes collect the RSSI ranges to each of the static nodes, and the ultrasonic values, and sends it to the base node. The base node collects information from all mobile nodes and sends the information to the computer over UART for processing. 

The mobile nodes also collect ranging information to the other mobile nodes, and alerts the user when they are in violation of social distancing guidelines. 

# Data rate
The data rate used will be 33 Hz. This is determined by zephyr's bluetooth advertising rates, and the fastest available advertising period is 30 ms. 

# Wireless network topology
![Wirreless network topology](https://github.com/a-fitzg/csse4011-project/blob/master/docs/wireless/Network_topology.png)


# Wireless packet structure

### Static node to mobile node (ultrasonic packet)
![Packet structure from static node with ultrasonic](https://github.com/a-fitzg/csse4011-project/blob/master/docs/wireless/Protocol_mobile_us.png)

### Static node to mobile node (non-ultrasonic packet)
![Packet structure from static node without ultrasonic](https://github.com/a-fitzg/csse4011-project/blob/master/docs/wireless/Protocol_static_no_us.png)

### Mobile node to base node
![Packet structure from mobile node](https://github.com/a-fitzg/csse4011-project/blob/master/docs/wireless/Protocol_mobile.png)
