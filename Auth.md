###POST /auth/register

####Params

- email: Account name
- secret: Password

###Response
- uid

###POST /auth/login

####Params

- email
- secret

####Response

- uid
- token

#### Response protocol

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