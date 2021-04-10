## Description

Delete user it is disabled by default.

In order to delete a user, you have to configure where to search the details in the JWT.

You can delete users by:
- WordPress User ID
- Email address.

These properties should be set in the JWT payload.
## Endpoint

#### Method: `DELETE`

#### URL: `https://{{yoursite}}/?rest_route=/simple-jwt-login/v1/users&JWT={{JWT}}&AUTH_KEY={{AUTH_KEY_VALUE}}`


## Screenshot

![](https://github.com/nicumicle/simple-jwt-login/blob/master/wordpress.org/assets/screenshot-5.png)

## Features

### Limit by IP address

You can limit the deletion of users to specific IP addresses for security reasons.

You can set multiple IP addresses, separated by commas.

Example: 
```
  127.0.0.1, 123.123.123.123
```
