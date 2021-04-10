## Description

This plugin allows users to generate JWT tokens based from WordPress user email and password.

In order to Get a new JWT, just make a POST request to /auth route with your WordPress email and password and the response will look something like this:

```
 {
     "success": true,
     "data": {
         "jwt": "NEW_GENERATED_JWT_HERE"
     }
 }
```

## Endpoints

### 1. Authentication

You will use this endpoint, in order to generate a JWT.

#### Method: `POST`

#### URL: `https://{{yoursite}}/?rest_route=/simple-jwt-login/v1/auth&email={{email}}&password={{password}}`


### 2. Refresh token
You can use this endpoint in order to refresh an expired token.

#### Method: `POST`

#### URL: `https://{{yoursite}}/?rest_route=/simple-jwt-login/v1/auth/refresh&JWT={{YOUR_JWT}}`

### 3. Validate token
You can validate if a token is valid or not, by sending a request to this endpoint.

If you have a valid JWT, details about the available WordPress user will be returned, and some JWT details.

#### Method: `POST`

#### URL: `https://{{yoursite}}/?rest_route=/simple-jwt-login/v1/auth/validate&JWT={{YOUR_JWT}}`

### 4. Revoke token
If you want to make sure a token can not be used anymore, just revoke it. This endpoint should be used on "log out".
#### Method: `POST`

#### URL: `https://{{yoursite}}/?rest_route=/simple-jwt-login/v1/auth/revoke&JWT={{YOUR_JWT}}`

## Screenshot

![](https://github.com/nicumicle/simple-jwt-login/blob/master/wordpress.org/assets/screenshot-5.png)

## Features