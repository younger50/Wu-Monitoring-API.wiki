Welcome to the Wu-Monitoring-API wiki!

# Introduction

Data store service is a service component in WuKong to store data, including data collected from physical sensors and online services, on permanent storage devices. 

# Terminology
### System
System is a location based entity, for example a house or an office. It contains devices and applications in that location. It can serve as permission management unit.

### Application
Application is a logical function base on devices inside a system.

### Device
Device is the basic IO unit in internet of thing, for example a sensor or an actuator.

### User
User can be a real person or an agent. API can define access permission of system for each user.

# Architecture


# Database Schema
### System
|Key|Value|Description|
|---|-----|-----------|
|id |String |id of system |
|Owner |String |user id of owner |
|Manager |String Array |user id list with write access |
|Member |String Array |user id list with read access |
|Application |String Array |application id list in this system |
|Device |String Array |device id list in this system |
| | | |

### Application
|Key|Value|Description|
|---|-----|-----------|
|id |String |id of application |
|logic |Object |logic definition of application |

### Device
|Key|Value|Description|
|---|-----|-----------|
|WuObject | | | 
|Type | | |
|Capacity | | |
|Network | | |
|Location | | |

### User
|Key|Value|Description|
|---|-----|-----------|
|id |String |System generated id |
|name |String |Username |
|password |String |Hashed password |
