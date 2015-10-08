## Get token by location
此接口，扩展了原生接口的参数，添加了新的methods，即“token-location”，通过传入cascaded的Token和 location，查询指定location的token.
**POST /v3/auth/tokens**

### Request Body:
> {
>     "auth": {
>         "identity": {
>             "methods": [
>                 "token-location"
>             ],
>             "token-location": {
>                 "token": <TOKEN_CASCADING>
> 		"location": <AZ_NAME>
>             }
>         }
>     }
> }

### Response:
> {
>     'token-id': <TOKEN_CASCADED>
> }