protocol: [[Protocol.AesJSON]]

### debug.ping

- initRequired: false
- params: null
- response: `"pong"`


### debug.sleep

- initRequired: false
- params: `"1s"` (string)
- response: `sleep 1s`

### init

- initRequired: false
- params:
    - uid: (int)
- response: null
- error: if uid is not found

### user.friendList

- params:
    - limit(optional): (int)
- response(list):
    - email
    - uid

### session.list

- params: nil
- response: (list)
