Jarvis Platform viene con un módulo de dashboard que permite el registro y visualización de Widgets. en el Demo se puede ver un dashboard de demostración donde se usa un widget del módulo usuarios.

## Registrar un Widget

Para el registro de un widget, En su service provider usando el método `boot`, puede usar la clase de widgets que se resuelve del contenedor de laravel y usar el método `registerWidget` que recibe un arreglo de arreglos donde cada uno de esos arreglos es un widget con los siguientes parámetros:

* name : Nombre del widget, sin espacios ni caracteres especiales.
* class: Nombre de la clase que se usará como widget, debe ser el Full Nombre de espacio.
* order: El orden del widget dentro del grupo
* group: El grupo al que pertenece el widget

```php

use Modules\Users\Widgets\TotalUsersWidget;

$widgets = app('app.widgets');
$widgets->registerWidget([
    [
        'name' => 'totalUsers',
        'class' => TotalUsersWidget::class,
        'order' => 1,
        'group' => 'demo'
    ]
]);
```

## La clase del widget

La clase que se registra como widget debe tener un método register quien es el que retorna el contenido del mismo, este contenido por lo general es HTML y puede venir de una vista como se muestra a continuación.

```php
use Modules\Users\Entities\User;

/**
 * Class TotalUsersWidget
 * Display Total Users Statistics
 * @package Modules\Users\Widgets
 */
class TotalUsersWidget {

    /**
     * @return string
     */
    public function register()
    {
        $totalUsers = User::count();
        $totalActive = User::where('active', 1)->count();
        $totalInactive = User::where('active', 0)->count();
        return view('users::widgets.total-users', compact('totalUsers', 'totalActive', 'totalInactive'))->render();
    }

}
```

## Renderizar un grupo de Widgets
Para renderizar los widgets registrados en un grupo, debe obtener una instancia de la clase `app.widgets` usando el contenedor de laravel y llamar el método `getWidgets($group)` pasando como parámetro el nombre del grupo que desea renderizar. A continuación el ejemplo usado en el módulo para mostrar los widgets en el grupo `demo`

```php
<?php namespace Modules\Dashboard\Http\Controllers;

use Pingpong\Modules\Routing\Controller;

class DashboardController extends Controller {
	
	public function index()
	{
        $widgets = app('app.widgets');
		return view('dashboard::index')->with('widgets', $widgets->getWidgets('demo'));
	}
	
}
```

Y en la vista: 

```html
<div class="row">
    {!! $widgets !!}
</div>
```