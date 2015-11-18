# Introduction
Welcome to the Wu-Monitoring-API wiki!  
Wu Monitoring API is a service component in WuKong to store and manage data, including data collected from physical sensors and online services. 

# Terminology
### User
User can be a real person or an agent. API can define access permission of system for each user.

### System
System is a location based entity, for example a house or an office. It contains devices and applications in that location. It can serve as permission management unit.
**Can be a master in wukong**

### Role
Define user permission group inside a system

### Device
Define Wu-object IO unit inside a system.

# Architecture
* A "UserDatabase" keeps entries of all users.  
* A "SystemDatabase" keeps entries of all systems.  
* Each system has its own "Database" to keeps track of internal data.  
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
|Owner |String Array |user id of owner |
|Manager |String Array |user id list with write access |
|Member |String Array |user id list with read access |
|Database |String |internal database id for this system |
|Comment |String |additional info about system |

### Internal database
Unique to each system, containing Application Collection, Device Collection and Data Collection

### Role Collection
User list for additional permission set

### Device Collection
Info of devices in a system

|Key|Value|Description|
|---|-----|-----------|
|WuObject ID |String |Wukong ID of device | 
|Name |String |Device name |
|Location |String |Device physical location inside the system |



### Data Collection
Sensing data of devices in a system

|Key|Value|Description|
|---|-----|-----------|
|WuObject ID |String |Wukong ID of device | 
|TimeStamp |String |time of data receive | 
|TimeCollect |String |time of data collect on device (optional) |
|Data |String |Entry of data | 

#### Note
###### TODO 10/26 **Survey time stamp storage**     
 Storage data: [64-bits of seconds from 1970/01/01 UTC](https://docs.mongodb.org/manual/reference/bson-types/#document-bson-type-date) , yet the API should support more format processing.  
###### TODO 10/26 **Permission access by Wukong master or plugin?**    
 Proposed: Wuplugin maintain login session and return key to wukobject for data upload, wu-plugin need ssh/https session to avoid Account/Password leak. Update key in a time period to avoid sniffer, since we assume wuobject is not able to use secured session.  