Via Composer
``` 
composer require 'aliukevicius/laravel-rbac:dev-master'
```

Add Service Provider to `config/app.php` in `providers` section
```php
'providers' => [
    // ...
    'Aliukevicius\LaravelRbac\RbacServiceProvider',
    // ...
]
```

Add Facade to `config/app.php` in `aliases` section
```php
'aliases' => [
    // ...
    'ActiveUser' => 'Aliukevicius\LaravelRbac\Facades\ActiveUser',
    // ...
]
```

Run 
``` 
php artisan vendor:publish
php artisan laravel-rbac:create-migrations
php artisan migrate
``` 
Add `checkPermission` middleware for the routes on which permissions checking should be enabled.

```php
Route::group(['middleware' => 'checkPermission'], function(){
...
});
```