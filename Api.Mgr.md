protocol: [[Protocol.AesJSON]]

### debug.ping

- initRequired: false
- params: null
- response: `"pong"`


### debug.sleep

- initRequired: false
- params: 
    - second: (int),
    - millisecond: (int)
- response: null

### init

- initRequired: false
- params:
    - uid: (int)
- response: null
- error: if uid is not found

### user.friendList

- params:
    - limit(optional): (int)
- response:
```
[{
    "name": "",
},{...}]
```