# testLogin
## 설명
로그인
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
Status Code: 200
Response Body:
{
  token: String
}
```

```YAML
Status Code: 404
Response Body:
{
  error: String
}
```


