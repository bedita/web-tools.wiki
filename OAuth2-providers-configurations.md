Here some basic configurations reference you can use to configure the `OAuth2Authenticator` and `OAuth2Identifier` classes.

```php
        'github' => [
            // OAuth2 class name
            'class' => '\League\OAuth2\Client\Provider\Github',
            // Provider class setup parameters - should be set in `app_local.php` to activate this provider
            'setup' => [
                'clientId' => '####',
                'clientSecret' => '####',
            ],
            // Provider authorization options
            'options' => [
                'scope' => ['read:user', 'user:email'],
            ],
            // Map BEdita user fields with auth provider data path

            'map' => [
                'provider_username' => 'login',
            ],
        ],
        'google' => [
            // OAuth2 class name
            'class' => 'League\OAuth2\Client\Provider\Google',
            // Provider class setup parameters ('redirectUri' will be added dynamically)
            'setup' => [
                'clientId' => '####',
                'clientSecret' => '####',
            ],
            // Provider authorization options
            'options' => [
                'scope' => ['https://www.googleapis.com/auth/userinfo.email'],
            ],
            // Map BEdita user fields with auth provider data path, using dot notation like 'user.id'
            'map' => [
                'provider_username' => 'sub',
                'username' => 'email',
                'email' => 'email',
                'name' => 'given_name',
                'surname' => 'family_name',
            ],
        ],
        'facebook' => [
            // OAuth2 class name
            'class' => '\League\OAuth2\Client\Provider\Facebook',
            // Provider class setup parameters ('redirectUri' will be added dynamically)
            'setup' => [
                'clientId' => '####',
                'clientSecret' => '####',
                'graphApiVersion' => 'v2.10',
            ],
            // Provider authorization options
            'options' => [
                'scope' => ['email'],
            ],
            // Map BEdita user fields with auth provider data path, using dot notation like 'user.id'
            'map' => [
                'provider_username' => 'id',
                'username' => 'email',
                'email' => 'email',
                'name' => 'first_name',
                'surname' => 'last_name',
                'title' => 'name',
            ],
        ],
```