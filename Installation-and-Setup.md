# Step 1: Composer
The Stormpath Laravel Auth Driver can be installed with composer. To install composer, visit [http://getcomposer.org](http://getcomposer.org) and follow instructions there.

`composer require stormpath/laravel-auth-driver`

# Step 2: Service Provider
Next, you will need to include the service provider in your `config/app.php` file. Find the providers section and add the following

```
'providers' => [
    ...
    Stormpath\Providers\StormpathServiceProvider::class
    ...
]
```

# Step 3: Configuration
You will now need to add the packages configuration file to provide your api keys. Run the following command to move the config file to your applications configuration path.

`php artisan vendor:publish`

Modify your new config, which can be found at `config/stormpath.php` and include your id, secret, and application in the locations provided.
