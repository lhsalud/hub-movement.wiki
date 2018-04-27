Welcome to the hub-movement wiki!

A wireless mesh network can predict the location of an asset within any appropriately configured facility using specialized hub devices.  While these hubs were known to be installed at specific locations from one another, personnel of a given facility can unplug a hub and move it to a different location. If that hub is plugged far enough away from its installed location, any location calculated using RSSI (received signal strength indicator) will include a high level of error as the actual location differs greatly from the assumed, installed location. I have written an initial prototype in Python  employing Principle Component Analysis to help predict the state of movement (moved/not moved) of hubs within this wireless mesh network.  

Language: Python 3.6.4 :: Anaconda, Inc.
Data: Local .xls file 