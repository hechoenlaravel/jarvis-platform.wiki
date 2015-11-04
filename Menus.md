Jarvis Platform utiliza [Pingpong Menus](https://sky.pingpong-labs.com/docs/2.1/menus) para administrar los menús de la aplicación. Por defecto utilizamos 2 secciones o espacios de menú en el sidebar. Uno para configuración y el sidebar normal.

## Agregando un Item al menu

Para agregar un item a algún menú utilizamos el Service Provider del módulo que va a agregar el menú. En dicho service provider utilizado el método boot, debemos obtener la instancia del menu al que le queremos agregar el item usando el FACADE MenuPing de la siguiente forma

```php
$menu = MenuPing::instance('sidebar');
```
En ese caso estamos obteniendo la instancia del menú sidebar. Usando los métodos ofrecidos por Pingpong agregaremos un nuevo item:

```php
$menu->url('module', 'Nuevo Módulo', ['icon' => 'fa fa-user']);
```
Esa es la forma mas sencilla de agregar un item al menú.

## Usando Dropdowns
Si queremos hacer un item que sea dropdown con varias opciones, podemos usar el método dropdown de la siguiente manera:

```php
$menuUser = MenuPing::instance('sidebarMenu');
$menuUser->dropdown('Menu de Usuario', function ($sub) {
    $sub->url('me/edit', 'Editar Perfil', ['icon' => 'fa fa-user']);
    $sub->divider();
    $sub->url('auth/logout', 'Cerrar Sesión', ['icon' => 'fa fa-sign-out']);
});
```
Note que el segundo parametro del método acepta un `clousure` donde podremos setear cada item de ese sub menú.

## Seteando el estado `Active`
Cuando creamos menús usualmente necesitamos que el item quede en un estado active cuando visitamos la url del mismo o alguna otra url que pueda estar relacionada. Para eso, Pingpong por defecto utiliza la URL del menú para verificar si el item es el actualmente activo, si es así el automáticamente va a setear dicho estado, pero si necesitamos que ese item este en estado activo en una URL distinta podemos pasar el parámetro active como un `clousure` donde retornamos el estado donde debe quedar activo así:

```php
$menuConfig = MenuPing::instance('config');
$menuConfig->whereTitle('Configuración', function($sub){
    /** 
    * En este caso los parámetros son
    * 1. Nombre de la ruta
    * 2. Texto del menu
    * 3. Parámetros para la ruta
    * 4. Orden del item dentro del menú, en este caso esta en la posición 1
    * 5. Arreglo de parámetros entre ellos active con el clousure.
    **/
    $sub->route('users.config', 'Usuarios', [], 1, ['active' => function(){
        $request = app('Illuminate\Http\Request');
        return $request->is('config/users*');
    }]);
});
```
Noten que ahí cualquier request que sea `config/users*` se usará para que ese item quede seleccionado.

## Integración con ACL
Casi siempre necesitamos que los items del menú estén disponibles de acuerdo a los permisos que tiene el usuario, para eso podemos usar el método `hideWhen` sobre el item que recibe un `clousure` como parámetro y espera que retorne un `bool` donde true es que se muestra y false que no. Ejemplo:

```php
$menu = MenuPing::instance('sidebar');
$menu->route('users.index', 'Usuarios', [], 2, ['icon' => 'fa fa-users', 'active' => function(){
        $request = app('Illuminate\Http\Request');
        return $request->is('users*');
    }])->hideWhen(function(){
        if(Auth::user()->ability('administrador-del-sistema', 'user-create,user-edit,user-delete,user-activate'))
        {
           return false;
        }
    return true;
    });
```
En ese caso si el usuario pertenece al grupo `administrador-del-sistema` o tiene alguno de los permisos `user-create,user-edit,user-delete,user-activate` retornamos `false` lo que le dice al menú que no debe ocultarlo, de lo contrario retornamos true para que si lo oculte.

Para mas información visitar [https://sky.pingpong-labs.com/docs/2.1/menus](https://sky.pingpong-labs.com/docs/2.1/menus) 