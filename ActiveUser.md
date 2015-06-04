This class is useful if you need to check roles/permissions for the logged in user.

By default `ActiveUser` alias uses `Aliukevicius\LaravelRbac\Services\ActiveUserService` class but it can be changed in `config/laravel-rbac.php` by changing `activeUserService` parameter.

`ActiveUser` class can also be accessed via `App::make('Aliukevicius\LaravelRbac\ActiveUser')` even if you change default `ActiveUserService` class via config.

**Check if user is authenticated**

ActiveUser::isAuthenticated();


**Check if user has role**

ActiveUser::hasRole($roleName)
