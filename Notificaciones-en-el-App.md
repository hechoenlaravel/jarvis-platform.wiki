Jarvis Platform cuenta con un sistema de `In app Notifications` que le permite utilizar una interfaz común para notificar a un usuario.

## Notificando al usuario

Si dese enviar una notificación a algún usuario puede agregar el Trait `Hechoenlaravel\JarvisFoundation\Traits\Notificable` en cualquier clase y tendrá acceso a un método `sendAppNotification` que recibe los siquientes parámetros.

* `$user` : Objeto o user id al cual se va a notificar (Si envía objeto debe tener la propiedad id, usualmente puede ser el Modelo `Modules\Users\Entities\User`)
* `$message` : String con el mensaje a enviar al usuario.
* `$type` : Tipo contextual (Bootstrap) del mensaje, puede ser `success`, `danger`, `warning`, `info`
* `$link` : Url para resolver usando el helper `url($link)` de laravel a donde se re direccionará al usuario cuando haga click para ver la notificación.

La firma del método es la siguiente:

```php
public function sendAppNotification($user, $message, $type = "info", $link = null);
```

## Ejemplo

```php
use Auth;
use Hechoenlaravel\JarvisFoundation\Traits\Notificable;

Class MyClass {

    use Notificable;

    public function method()
    {
        $user = Auth::user();
        $this->sendAppNotification($user, 'Te invitamos a participar de la encuesta No 51', 'info', 'survey/51');
    }
}
```
 ## Eventos
Se disparan 2 eventos cuando un usuario interactúa con la notificación. Si es lectura por primera vez se dispara `Hechoenlaravel\JarvisFoundation\Notifications\SendAppNotification\Events\NotificationWasReaded`, en caso de que ya no sea la primera vez solo se dispara `Hechoenlaravel\JarvisFoundation\Notifications\SendAppNotification\Events\NotificationWasOpened`, tenga en cuenta que en los 2 casos este último evento se dispara.