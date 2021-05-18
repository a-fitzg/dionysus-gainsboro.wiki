# Sensors
This project will use RSSI sensing as well as ultrasonic sensors. Some of the mobile nodes will have ultrasonic sensors, and they will broadcast their detected range to the mobile nodes. 

# Sensor integration
The sensor readings will be combined in software after the base node. A python program will combine the two measurements with a Kalman filter to determine a more accurate distance measurement from each static node. 