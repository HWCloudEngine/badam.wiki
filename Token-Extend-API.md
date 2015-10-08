## Get token by location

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