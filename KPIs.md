1) Planning - Functional block diagrams and flowcharts
    * Flowcharts are to be completed and filled out for each program that is to be running in the system.
    * Block diagrams are to be used to show components' integration into the 
      overall system.

2) Static nodes and RSSI ranging
    * All static nodes are to be functional, broadcasting packets for the 
      mobile nodes to take RSSI readings from.
    * Ultrasonic nodes must broadcast ultrasonic range
    * Mobile node must be able to determine location relative to static nodes 
      based on RSSI signal strength to each of the static nodes

3) Ultrasonic sensing
    * Must access the ultrasonic sensor and take measurements
    * Must transmit ranging information over bluetooth to mobile nodes

4) Social distancing guidelines
    * Mobile nodes must sense distances to other mobile nodes
    * Mobile nodes must alert the user if they are within COVID distance limit
      to another mobile node
    * Mobile nodes must know node addresses of family member or house residents
      who would be exempt from the COVID distance limit

5) Dashboard
    * Must choose and import data into appropriate web dashboard
    * Wireless connection must be made between mobile nodes and dashboard 
      through the use of a static node connected to a computer.
    * Data must update in real-time

6) KNN and data fusion
    * Must select appropriate data fusion technique (Kalman filter or particle 
      filtering may be used.)
    * Must collect sufficient training data for KNN-based location sensing
    * Must be able to track users between multiple rooms, corridors, and spaces
