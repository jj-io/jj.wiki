protocol: [[Protocol.Http]]

###POST /auth/register
----

####Params

- email: Account name
- secret: Password

####Response
- uid string

###POST /auth/login
----

####Params

- email string
- secret string

####Response

- uid string
- token string
- mgraddr []string
- notifyaddr []string

###POST /auth/init
----

####Params
- token stirng
- uid string

####Response
- mgraddr []string
- notifyaddr []string

### Response protocol
----

- Success

```
{
    "result":200,
    <response>
}
```

- Failed

```
{
    "result":400,
    "reason":"Email has been taken."  #this field will be used to show to user
}
```

- Maintain

```
{
    "result":500,
    "reason":"http://maintainurl." # this url will be opened directly
}
```