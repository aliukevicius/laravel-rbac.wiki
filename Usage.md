If you have installed this package as described in [Installation](/aliukevicius/laravel-rbac/wiki/Installation) then for simple usage you don't need to do anything else.

For how to check authenticated users roles and etc. go to [ActiveUser](/aliukevicius/laravel-rbac/wiki/ActiveUser)

## Role relationship for the user

If you need to have relationship with roles in your `User` model the add `Aliukevicius\LaravelRbac\Traits\UserRoles` trait to your `User` model

```php

//...
use Aliukevicius\LaravelRbac\Traits\UserRoles

class User extends Model implements AuthenticatableContract, CanResetPasswordContract {

    use UserRoles;

    // ...

}

```

## Assigning roles for the user
```php
$roleService = App::make('Aliukevicius\LaravelRbac\Services\RoleService');

$roleService->attachRole($userId, 1); // assign role with ID 1
$roleService->attachRole($userId, [1, 2, 5]); // assign roles with IDs 1, 2, 5

$roleService->attachRoleByName($userId, 'role1'); // assign 'role1' role
$roleService->attachRoleByName($userId, ['role1', 'role2']) // assign 'role1' and 'role2' roles
```

## Removing roles from user
```php 
$roleService = App::make('Aliukevicius\LaravelRbac\Services\RoleService');

$roleService->detachRole($userId, 1); // remove role with ID 1
$roleService->detachRole($userId, [1, 2, 5]); // remove roles with IDs 1, 2, 5

$roleService->detachRoleByName($userId, 'role1'); // remove role with name 'role1'
$roleService->detachRoleByName($userId, ['role1', 'role2']); // remove roles with names 'role1' and 'role2'
```

## Get all user roles
```php
$roleService = App::make('Aliukevicius\LaravelRbac\Services\RoleService');
$userRoles = $roleService->getUserRoles($userId);
```