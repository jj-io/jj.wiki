protocol: [[Protocol.AesJSON]]

### debug.ping

- params: null
- response: `"pong"`


### debug.sleep

- params: 
```
{
    second: (int),
    millisecond: (int)
}
```
- response: null

## init

- params:
```
{
    uid: (int)
}
```
- response: null
- error: if uid is not found
