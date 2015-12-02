## Category: Demo
### Scenario 
Single static system   
Single static account   
Can add device and send data of that device   


### Method: Login
Send user account and password to get API key.   
!! Need SSL in the future   

```
POST /demo/login
```

#### Parameters

|Key|Value|Description|
|---|-----|-----------|
|Name |String |Username |
|Password |String |Hashed password |

#### Example
```json
{
  "Name":"demouser",
  "Password":"wukong1234",
}
```

#### Response
```
Status: 200 OK
```

```json
{
  "status":"login success",
  "apikey":"abc123",
}
```

```
Status: 401 Unauthorized
```

```json
{
  "status":"invalid account or password"
}
```

### Method: CreateDevice
Create a new wukong device in the system

```
POST /demo/create_device?apikey=KEY
```

#### Parameters
##### URL query
|Key|Value|Description|
|---|-----|-----------|
|apikey |String |Authentication Key |  

##### Post Body
|Key|Value|Description|
|---|-----|-----------|
|WuID |String |Wukong ID of device | 
|Name |String |Device name |
|Location |String |Device physical location inside the system |


#### Example
```json
{
  "WuID":"5566",
  "Name":"lightsensor",
  "Location":"bedroom"
}
```

#### Response
```
Status: 200 OK
```

```json
{
  "status":"create device success"
}
```

```
Status: 401 Unauthorized
```

```json
{
  "status":"invalid key"
}
```

### Method: GetDevices  
List all devices in the system   



### Method: SendData
Send data from device to server

```
POST /demo/send_data?apikey=KEY
```

#### Parameters
##### URL query
|Key|Value|Description|
|---|-----|-----------|
|apikey |String |Authentication Key |  

##### Post Body
|Key|Value|Description|
|---|-----|-----------|
|WuID |String |Wukong ID of device | 
|Time |String |Time of data collection on device |
|Data |String |Entry of data |

! Time can be save as 64bit integer   

#### Example
```json
{
  "WuID":"5566",
  "Time":"2015/11/11 11:10",
  "Data":"11"
}
```

#### Response
```
Status: 200 OK
```

```json
{
  "status":"data feed success"
}
```

```
Status: 401 Unauthorized
```

```json
{
  "status":"invalid key"
}
```

### Method: GetDeviceData  
Get collected data of a specific device    
! Can get data in a time range
