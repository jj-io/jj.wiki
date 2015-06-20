### Login

- Procedure

    ```
             Email + Password with salt + HTTPS  
    Client -------------------------------------> Server  
           <-------------------------------------  
                       Secret + HTTPS  
    ```

- Success

    ```
    HTTP 200
    /r/n
    [secret]
    ```

- Failed

    ```
    HTTP 401
    /r/n
    [reason]
    ```

- Maintain

    ```
    HTTP 302
    Location:[url to be opened]
    /r/n
    ```

### Protocol detail 

Length  | Body                   |
--------|------------------------|
4 bytes | AES + Token + Msgpack |

### Body Encryption

encryption: `aes(msgpack(data struct))`
* AES is using CFB mode, Token is a 32bytes string 
* Example:

key | value |
---|---|
token|`aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa`|
iv|`0x00~0x0f`|
src| `fuckyoufuckyoufuckyoufuckyoufuckyoufuckyou` |
dest(base64 with stdencoding)| `9edxYuCjuqHpIRAm7vwKy88uzw9EWSVWON9D2rR4LTJyuq0YAnbWPjgy` |
---|---|
token|`aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa`|
iv|[]byte(`"b1d15254f0f0417d"`)|
src| `fuckyoufuckyoufuckyoufuckyoufuckyoufuckyou` |
dest(base64 with stdencoding)| `qS49vdYuONuAdVQZkk8Fh+mdWkgWhgf6rOuS62lGluhZZ+loYJZy5yS5` |
  
### Decrypted Body

- Request (Client -> Server)
```
{
    version: 0,
    sequence_number: [++last_one, start from 0],
    request: {
        path: /friends/add,
        params: {
            uid: 1234567
        }
    }
}
```

- Response (Server -> Client)
```
{
    sequence_number: [match request's sequence_number],
    response: {
        error: [reason], #if have this field, means that request failed.
        result: {
            list:[]
        }
    }
}
```