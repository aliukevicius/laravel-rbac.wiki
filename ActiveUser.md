This class is useful if you need to check roles/permissions for the authenticated user.

By default `ActiveUser` alias uses `Aliukevicius\LaravelRbac\Services\ActiveUserService` class but it can be changed in `config/laravel-rbac.php` by changing `activeUserService` parameter.

`ActiveUser` class can also be accessed via `App::make('Aliukevicius\LaravelRbac\ActiveUser')` even if you change default `ActiveUserService` class via config.


***

Check if user is authenticated
```php
ActiveUser::isAuthenticated();
```

Check if authenticated user has role using role name
```php
ActiveUser::hasRole($roleName);
```

Check if authenticated user has role using role id
```php
ActiveUser::hasRoleById($roleId);
```

Check if authenticated user has permission using route name (route `as` attrobute)
```php
ActiveUser::checkPermissionByRouteName($routeName);
```

Check if authenticated user has permission using route action name (eg. Aliukevicius\LaravelRbac\Controllers\RoleController@index)
```php
ActiveUser::checkPermissionByRouteName($routeName);
```

Get authenticated user
```php
ActiveUser::getUser();
```

Get authenticated user id
```php
ActiveUser::getUserId();
```

Get authenticated user roles
```php
ActiveUser::getUserRoles();
```



