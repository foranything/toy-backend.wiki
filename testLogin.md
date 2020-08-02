# testLogin

## Request
```YAML
Request URL: /testLogin
Request Method: POST
Request Header: 
Request Body: 
{
  id: String,
  pw: String
}
```

## Response
```YAML
status: 200
```
```YAML
Response Body:
{
  token: String
}
```

```YAML
status: 404
```
```YAML
Response Body:
{
  error: String
}
```

