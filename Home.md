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
* A "UserDatabase" keeps entries of all users.  
* A "SystemDatabase" keeps entries of all systems.  
* Each system has its own "InternalDatabase" to keeps track of internal data.  
* The Internal Database contain three collections: for system applications, devices and sensing data.

# Database Schema
### User Database
Info of users in API

|Key|Value|Description|
|---|-----|-----------|
|Id |String |id of user |
|Name |String |Username |
|Password |String |Hashed password |

### System Database
Info of systems in API

|Key|Value|Description|
|---|-----|-----------|
|Id |String |id of system |
|Name |String |system name |
|Owner |String |user id of owner |
|Manager |String Array |user id list with write access |
|Member |String Array |user id list with read access |
|Database |String |internal database id for this system |
|Comment |String |additional info about system |
|Legacy ↓↓↓ | |Unidentified info from old documentation |
|FBP | | |
|Gateway | | |
|WuClass | | |

### Internal database
Unique to each system, containing Application Collection, Device Collection and Data Collection

### Application Collection
Info of applications in a system

|Key|Value|Description|
|---|-----|-----------|
|Id |String |id of application |
|Name |String |Application name |
|Logic |String??? |logic definition of application |

### Device Collection
Info of devices in a system

|Key|Value|Description|
|---|-----|-----------|
|Id |String |id of device |
|Name |String |Device name |
|Location |String |Device physical location inside the system |
|Legacy ↓↓↓ | |Unidentified info from old documentation |
|WuObject | | | 
|Type | | |
|Capacity | | |
|Network | | |

### Data Collection
Sensing data of devices in a system

|Key|Value|Description|
|---|-----|-----------|
|DeviceId |String |id of data creator device |
|TimeStamp |String |time of data creation |
|Data |String |Entry of data |
