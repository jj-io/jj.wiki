### Protocol detail 

Header - 4Byte | Meta - Msgpack   | Body - Aes(Token, Msgpack)      |
---------------|------------------|---------------------------------|
TotalLength    | Seq+Version+Path | RequestParams or ResponseResult |

### how to read

When a request/response is coming, read the first 4 byte to determine the total length of request.
So you can read `Meta` and `Body` in one syscall and put it into memory.
Send the raw bytes to a worker thread and start to read the next request/response.

### Header

`Header` is a uint32 number, the length of `Meta` and `Body`.

### Meta
- Request Meta
```
{
    version: 0,
    seq: [++last_one, start from 0],
    path: "ping",
}
```

- Response Meta
```
{
    seq: [match request's sequence_number],
    error: [reason], #if have this field, means that request failed.
}
```

### Body Encryption

encryption: `aes(Token, iv, msgpack(data struct))`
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

