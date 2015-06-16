###Method

POST

###Params

- email: Account name
- secret: Password

### Response

- Success

```
{
    "result":200,
    "uid":"abcdefg"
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