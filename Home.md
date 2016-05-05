For installing in Lumen:

    $app->register(App\Providers\JwtAuthGuardServiceProvider::class);


At config/auth.php:

    'defaults' => [
            'guard' => 'api',
            'passwords' => 'users',
        ],

       'guards' => [
            'api' => [
                'driver' => 'jwt-auth-trackware',
                'provider' => 'users'
            ],
 
        ],