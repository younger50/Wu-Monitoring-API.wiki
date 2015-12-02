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
  "key":"abc123",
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
POST /demo/create_device
```

#### Parameters
|Key|Value|Description|
|---|-----|-----------|
|WuID |String |Wukong ID of device | 
|Name |String |Device name |
|Location |String |Device physical location inside the system |
|Key |String |Authentication Key |  

#### Example
```json
{
  "WuID":"5566",
  "Name":"lightsensor",
  "Location":"bedroom",
  "Key":"abc123"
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
POST /demo/send_data
```

#### Parameters
|Key|Value|Description|
|---|-----|-----------|
|WuID |String |Wukong ID of device | 
|Time |String |Time of data collection on device |
|Data |String |Entry of data |
|Key |String |Authentication Key |  

#### Example
```json
{
  "WuID":"5566",
  "Time":"2015/11/11 11:10",
  "Data":"11",
  "Key":"abc123"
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
