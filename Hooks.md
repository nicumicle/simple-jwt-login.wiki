## Description

This plugin allows advanced users to link some hooks with the plugin and perform some custom scripts.

You are able to enable/disable any of these hooks.

## Screenshot 

![](https://github.com/nicumicle/simple-jwt-login/blob/master/wordpress.org/assets/screenshot-8.png) 

## List Of Hooks

#### 1. simple_jwt_login_login_hook
 - **type**: action
 - **parameters**: Wp_User $user
 - **description**: This hook it is called after the user has been logged in.

#### 2. simple_jwt_login_redirect_hook
- **type**: action
- **parameters**: string $url, array $request
- **description**: This hook it is called before the user it will be redirected to the page he specified in the login section.

#### 3. simple_jwt_login_register_hook
- **type**: action
- **parameters**: Wp_User $user, string $plain_text_password
- **description**: This hook it is called after a new user has been created.

#### 4. simple_jwt_login_delete_user_hook
- **type**: action
- **parameters**: Wp_User $user
- **description**: This hook it is called right after the user has been deleted.

#### 5. simple_jwt_login_jwt_payload_auth
- **type**: filter
- **parameters**: array $payload, array $request
- **return**: array $payload
- **description**: This hook is called on /auth endpoint. Here you can modify payload parameters.

#### 6. simple_jwt_login_no_redirect_message
- **type**: filter
- **parameters**: array $payload, array $request
- **return**: array $payload
- **description**: This hook is called on /autologin endpoint when the option No Redirect is selected. You can customize the message and add parameters.


## Examples

#### Send an email after a new user has been created.

```
add_action( 'simple_jwt_login_register_hook', function($user, $password){
    $to      = $user->user_email;
    $subject = 'Welcome';
    $message = '
               Welcome to My Site. Your new user credentials are: 
               email: ' . $to .'
               password: '. $password;
    wp_mail($to, $subject, $message);
   }, 10, 2);
```

####  Add some custom data in the JWT payload on the `/auth` endpoint 

```
add_filter('simple_jwt_login_no_redirect_message',function($payload, $request){
    $payload['myvalue'] = 'somevalue';

    return $payload;
},10, 2);
```

#### Dynamic Redirection URLs After Login
In order to achieve this, you need to check the option `Include request parameters used for login link in the REDIRECT URL` from the Login section. After that, in your login URL, add one new parameter `&page=your_page`

```
add_action('simple_jwt_login_redirect_hook', function($url, $request){
       $page = isset($_REQUEST['page'])
           ? $_REQUEST['page']
           : null;
       if($page === null){
            wp_redirect($url);
             return;
       } 
       switch($page){
          case "page1":
              wp_redirect('https://site1.com');
              break;
           case "page2": 
              wp_redirect('https://site2.com');
              break;   
       }
},10,2);
```