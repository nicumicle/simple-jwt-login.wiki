## Description

This plugin also allows you to create WordPress users.

This option is disabled by default, but you can enable it at any time.

In order to create users, you just have to make a POST request to the route URL, and send an email and a password as parameter and the new user will be created.

## Endpoint

#### Method: `POST`

#### URL: `https://{{yoursite}}/?rest_route=/simple-jwt-login/v1/users&email={{email}}&&password={{password}}&AUTH_KEY={{AUTH_KEY_VALUE}}`


## Screenshot

![](https://github.com/nicumicle/simple-jwt-login/blob/master/wordpress.org/assets/screenshot-4.png)

## New types of users

You can select the type for the new users: 
- editor
- author
- contributor
- subscriber
- any custom role that you have set up in your WordPress

## New User properties 

These properties can be passed in the request when the new user is created.

- **email** : (required) (string) The user email address.
-** password** : (required) (string) The plain-text user password.
- **user_login** : (string) The user’s login username.
- **user_nicename** : (string) The URL-friendly user name.
- **user_url** : (string) The user URL.
- **display_name** : (string) The user’s display name. Default is the user’s username.
- **nickname** : (string) The user’s nickname. Default is the user’s username.
- **first_name** : (string) The user’s first name. For new users, will be used to build the first part of the user’s display name if $display_name is not specified.
- **last_name** : (string) The user’s last name. For new users, will be used to build the second part of the user’s display name if $display_name is not specified.
- **description** : (string) The user’s biographical description.
- **rich_editing** : (string) Whether to enable the rich-editor for the user. Accepts ‘true’ or ‘false’ as a string literal, not boolean. Default ‘true’.
- **syntax_highlighting** : (string) Whether to enable the rich code editor for the user. Accepts ‘true’ or ‘false’ as a string literal, not boolean. Default ‘true’.
- **comment_shortcuts** : (string) Whether to enable comment moderation keyboard shortcuts for the user. Accepts ‘true’ or ‘false’ as a string literal, not boolean. Default ‘false’.
- **admin_color** : (string) Admin color scheme for the user. Default ‘fresh’.
- **use_ssl** : (bool) Whether the user should always access the admin over https. Default false.
- **user_registered** : (string) Date the user registered. Format is ‘Y-m-d H:m:s’.
- **user_activation_key** : (string) Password reset key. Default empty.
- **spam** : (bool) Multisite only. Whether the user is marked as spam. Default false.
- **show_admin_bar_front** : (string) Whether to display the Admin Bar for the user on the site’s front end. Accepts ‘true’ or ‘false’ as a string literal, not boolean. Default ‘true’.
- **locale** : (string) User’s locale. Default empty.

## Features 

### Limit user registration

Also, you can limit the user creating only for specific IP addresses or specific email domains.

### Random password generator

Another cool option is “Generate a random password when a new user is created”.
If this option is selected, the password is no more required when a new user is created, instead, a random password will be generated.

### Force login flow after register

Another option that you have for registered users is “Initialize force login after register”.
When the user registration is completed, the user will continue on the flow configured on the login configuration.

If auto-login is disabled, this feature will not work and the registered user will go on a normal flow and return a JSON response.


### Custom user meta

If you want to add custom user_meta on user creation, just add the parameter user_meta with a JSON. 
This will create user_meta for the new user.

Example: 
```
user_meta={“meta_key”:”meta_value”,”meta_key2″:”meta_value”}
```



