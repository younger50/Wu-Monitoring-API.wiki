# Introduction
Welcome to the Wu-Monitoring-API wiki!  
Wu Monitoring API is a service component in WuKong to store and manage data, including data collected from physical sensors and online services. 

# Terminology
### System
System is a location based entity, for example a house or an office. It contains devices and applications in that location. It can serve as permission management unit.

### Application
Application is a logical function based on devices inside a system.

### Device
Device is the basic IO unit in internet of thing, for example a sensor or an actuator.

### User
User can be a real person or an agent. API can define access permission of system for each user.

# Architecture


# Database Schema
### System
Info of systems in API

|Key|Value|Description|
|---|-----|-----------|
|Id |String |id of system |
|Owner |String |user id of owner |
|Manager |String Array |user id list with write access |
|Member |String Array |user id list with read access |
|Application |String Array |application id list in this system |
|Device |String Array |device id list in this system |
|Comment |String |additional info about system |
|Legacy ↓↓↓ | |Unidentified info from old documentation |
|FBP | | |
|Gateway | | |
|WuClass | | |

### Application
Info of applications in a system

|Key|Value|Description|
|---|-----|-----------|
|Id |String |id of application |
|Name |String |Application name |
|Logic |String??? |logic definition of application |

### Device
Info of devices in a system

|Key|Value|Description|
|---|-----|-----------|
|Id |String |id of device |
|Name |String |Device name |
|Location |String |Device location inside the system |
|Legacy ↓↓↓ | |Unidentified info from old documentation |
|WuObject | | | 
|Type | | |
|Capacity | | |
|Network | | |

### Data
Sensing data of devices in a system

|Key|Value|Description|
|---|-----|-----------|
|DeviceId |String |id of data creator device |
|TimeStamp |String |time of data creation |
|Data |String |Entry of data |

### User
Info of user in API

|Key|Value|Description|
|---|-----|-----------|
|Id |String |id of user |
|Name |String |Username |
|Password |String |Hashed password |