###Method

POST

###Params

- email: Account name
- secret: Password

### Response

- Success

```
{
    "result":"OK",
    "uid":"abcdefg"
}
```

- Failed

```
{
    "result":"failed",
    "reason":"Email has been taken."  #this field will be used to show to user
}
```

- Maintain

```
{
    "result":"maintain",
    "url":"http://maintainurl." # this url will be opened directly
}
```