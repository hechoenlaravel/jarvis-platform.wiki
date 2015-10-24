Jarvis Platform viene con un módulo de usuarios que implementa el sistema de autenticación nativo de Laravel, este módulo viene en el core y es responsable de la administración de usuarios, permisos, roles y ACL.

## Administración de usuarios.

En el menú, encontrará un enlace que le mostrará el listado de usuarios, acá puede buscar usuarios, editar su información, cambiar su rol o foto de perfil.

## Roles y permisos

Para la administración de roles y permisos se utiliza [Entrust](https://github.com/Zizaco/entrust) el cual nos da varias posibilidades para proteger secciones de la aplicación. Por defecto se crea un rol de administrador quien tiene acceso a todo el módulo de usuarios y sus acciones. 

Puede administrar roles y permisos usando la opción de `configuración/roles y permisos`. podrá crear roles y administrar sus permisos.

## Creando Roles y Permisos

Como parte del proceso de instalación de su módulo, puede tener la necesidad de crear tanto roles como permisos relevantes para su módulo. Para esto puede usar el Modelo `Modules\Users\Entities\Role` que hace parte del módulo de usuarios como se muestra a continuación.

```php

use Modules\Users\Entities\Role;

$admin = Role::create([
        'display_name' => 'Administrador del sistema',
        'description' => 'Administrador general del sistema'
    ]);
```

Para el caso de permisos, puede usar el Modelo `Modules\Users\Entities\Permission` como se muestra a continuación.

```php
$create = Permission::create([
        'name' => 'user-create',
        'display_name' => 'Crear Usuarios',
        'description' => 'Crea usuarios en el sistema',
        'module' => 'users'
    ]);
```

El índice `module` hace referencia al `alias` del módulo que se encuentra en `module.json`. verifique que sean iguales.

## Asignando Permisos a un Rol

Una vez creamos el rol y los permisos, podremos asignar el permiso al rol usando el método `attachPermissions` del modelo `Role` como se muestra a continuación.

```php
$admin->attachPermissions([$create]);
``` 

## Re dirección después del login

Una vez se hace el login, el módulo buscará en la variable ambiente el URI donde debe re direccionar. Si desea cambiar el URI por defecto que es `dashboard` cambie el valor de `URI_AFTER_LOGIN` en su archivo `.env` como se muestra a continuación.

```bash
URI_AFTER_LOGIN=/dashboard
```

## Restringir URLs con el ACL

La gran mayoría de las veces, deseamos bloquear la vista de una ruta basado en el permiso que tenga o no el usuario o su rol, para eso Entrust nos da una forma super sencilla de hacerlo. En el service provider puede agregar estas restricciones de la siguiente forma:

```php
\Entrust::routeNeedsRoleOrPermission('users*', ['administrador-del-sistema'],['user-create', 'user-edit', 'user-delete', 'user-activate'], null, false);
```

Esto verificará que el usuario pertenezca al grupo de `administrador-del-sistema` o que tenga alguno de los permisos en el tercer parámetro cuando acceda a cualquier ruta `users`. 

Para mas métodos de restricción por favor visitar la documentación de [Entrust](https://github.com/Zizaco/entrust#checking-for-roles--permissions)
