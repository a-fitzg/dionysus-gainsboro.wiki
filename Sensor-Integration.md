# Sensors
This project will use RSSI sensing as well as ultrasonic sensors. Some of the mobile nodes will have ultrasonic sensors, and they will broadcast their detected range to the mobile nodes. 

# Sensor integration
The sensor readings will be combined in software after the base node. KNN and multilaterial are applied to acquire the location of the mobile node. Training data for KNN is acquired by gathering rssi datas at specific points. Since there is large area to be covered, the strongest 5 or 6 rssi signal between mobile and static nodes are picked to acquire a more accurate multilateration output. Multiple KNN and multilateration output reading are gathered and is past through a Kalman filter to filter out any outlier data.