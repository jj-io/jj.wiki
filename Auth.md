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
- notify_server_addr []string
- op_server_addr []string

###POST /auth/init
----

####Params
- token stirng
- uid string


####Response
- notify_addr []string
- op_server_addr []string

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
    "url":"http://maintainurl." # this url will be opened directly
}
```