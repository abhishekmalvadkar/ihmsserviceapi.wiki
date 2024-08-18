### Context

We need to design dynamic header implementation.

### Database changes

[header_config table design](https://github.com/abhishekmalvadkar/ihmsserviceapi/wiki/TBL-:-header_config)

[header_mapping table design](https://github.com/abhishekmalvadkar/ihmsserviceapi/wiki/TBL-:-header_mapping)

### Backend changes

#### Service

ihmsserviceapi

#### Endpoint

```yml
/api/ihms/headers/fetch-headers
```

#### Http Method

POST

#### Request Payload

[Fetch Headers API Request Payload](https://github.com/abhishekmalvadkar/ihmsserviceapi/wiki/Fetch-Headers-API-Request-Payload)

### Response Payload

[Fetch Headers API Response Payload](https://github.com/abhishekmalvadkar/ihmsserviceapi/wiki/Fetch-Headers-API-Response-Payload)

#### Deep Dive

Take menu id from request payload.

Take role id which will come in request header from JWT token.

By using role id and menu id fetch header mapping list along
with header config from header_mapping table sort by display
order in assending order.

By using that fetched list, create above required fetch headers
API response.

### Frontend changes

Create dynamic table component which will support headers and content
which will come from backend.

