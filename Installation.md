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
    Route::resource('test', 'TestController);
    
    Route::get('permissions', [
        'as' => 'test.permissions',
        'uses' => 'TestController@permissions'
    ]);
});

Route::resource('test', 'TestController);

Route::get('permissions', [
    'as' => 'test.permissions',
    'uses' => 'TestController@permissions'
    'middleware' => 'checkPermission'
]);
Route::resource('test', 'TestController, ['middleware' => 'checkPermission']);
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