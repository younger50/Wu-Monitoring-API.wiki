## Category: Authentication
### Method: CreateUser
Create a user information which involve the WuKong system. This created user have authority to build and store & access system data which is belong to this user.
```
POST /create_user
```

#### Parameters
| Name | Type | Description |
| --- | --- | --- |
| user | String | User ID |
| password | String | Password |
| age | Number | User's age |

#### Example
```json
{
  "user":"chen_hao",
  "password":"chenhao##*(a",
  "age":22
}
```

#### Response
```
Status: 200 OK
```

```json
{
  "status":"create successfully"
}
```