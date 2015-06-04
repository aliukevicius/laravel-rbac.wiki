## Installation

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

For route to have permissions check it should have a Controller, name (`as` attribute) and `checkPermission` middleware assigned to it.

```php
Route::group(['middleware' => 'checkPermission'], function(){
    Route::resource('test', 'TestController');
    
    Route::get('permissions', [
        'as' => 'test.permissions',
        'uses' => 'TestController@permissions'
    ]);
});

Route::resource('test', 'TestController');

Route::get('permissions', [
    'as' => 'test.permissions',
    'uses' => 'TestController@permissions'
    'middleware' => 'checkPermission'
]);
Route::resource('test', 'TestController', ['middleware' => 'checkPermission']);
```

Permissions doesn't work with closure routes or routes which has no name (`as` attribute) assigned to it. Route without `checkPermission` middleware will also not have permission checking.

```php
// permissions won't be generated for the routes below
Route::group(['middleware' => 'checkPermission'], function(){    
    Route::get('index', [
        'uses' => 'TestController@index'
    ]);
    
    Route::get('permissions', function(){
        // ....
    });
});

Route::get('index', [
    'uses' => 'TestController@index'
]);

Route::get('permissions', function(){
    // ....
});
```

Publish vendor assets if you haven't done it during installation `php artisan vendor:publish`

Go to `config/laravel-rbac.php` and change `routePermissionChecking` to `false` to disable permission checking

```php
    // ...
    'routePermissionChecking'   => false,
    // ...
```

Go to `yourproject.com/roles` and create some user roles.

Generate permission list by going to `yourproject.com/permissions` and pressing `Refresh permission list` or run this command `php artisan laravel-rbac:update-permission-list`

In the same `yourproject.com/permissions` page add permissions for the roles and save them.


Change `routePermissionChecking` back to `true`. And that's it. Permission checking has been set up.
