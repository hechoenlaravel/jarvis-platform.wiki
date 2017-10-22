Jarvis Platform busca generar herramientas útiles dentro del ecosistema para agilizar y brindar mas posibilidades al usuario, dentro de ese conjunto de herramientas están las entidades y los campos. Piense en una entidad como una tabla de la DB, y un campo como una columna. Imagine que en uno de sus módulos quiere darle la oportunidad al usuario de administrar los campos de una tabla como se ve en los campos de perfil de el módulo de usuarios. De eso se trata este componente que hace parte del Foundation de Jarvis Platform y que es muy fácil de usar.

## Creando una entidad
Lo primero que necesitamos es crear una entidad, si usted tiene una migración puede crear la entidad que hace referencia a esa tabla sin que Jarvis cree la tabla como tal, de esa forma aun puede usar las migraciones para mantener la estructura base de las tablas de su módulo. Si desea, Jarvis Platform también puede crear la tabla por usted.

Para ilustrar esto de una forma mas sencilla y tangible, vamos a usar el módulo de usuarios de Jarvis Platform. Lo primero que hicimos fue crear una migración para la tabla de users.

```php
Schema::create('users', function (Blueprint $table) {
    $table->increments('id');
    $table->string('name');
    $table->string('uuid')->index()->unique();
    $table->string('email')->unique();
    $table->string('password', 60);
    $table->boolean('active')->index()->default(1);
    $table->integer('avatar')->unsigned()->index()->nullable();
    $table->rememberToken();
    $table->timestamps();
    $table->softDeletes();
});
```
Hasta acá todo es normal, pero como parte del proceso de instalación después de correr las migraciones registramos la tabla app_users como una entidad usando el comando `EntityGeneratorCommand`. Como se usa el command bus y tenemos Middleware y Handlers definidos para lat tarea se ha creado un trait que le ayudará en esta tarea.

```php
use Hechoenlaravel\JarvisFoundation\Traits\EntityManager;

class EntitiesGenerator
{

    use EntityManager;

    /**
     * Create the users entity
     * @return mixed
     */
    public function createUsersEntity()
    {
        $data = [
            'namespace' => 'app',
            'name' => 'users:entity.users.name',
            'description' => 'users:entity.users.description',
            'slug' => 'users',
            'locked' => 1,
            'create_table' => 0,
            'table_name' => 'users'
        ];
        $entity = $this->generateEntity($data);

        return $entity;
    }
}
```
Veamos que necesita el arreglo `$data`.
* **namespace** : Es el nombre de espacio virtual de la entidad, para evitar colisiones, esto se traduce como el prefijo de la tabla en la DB
* **name** : El nombre de la entidad, estamos pasando el `key` para usar el helper de `trans` y así obtener el nombre de la entidad desde los archivos de lenguaje.
* **description** : Descripción de la entidad, también se trae desde los archivos de lenguaje.
* **slug** : Nombre amigable de la entidad en formato slug, tenga en cuenta que este nombre es el que se utilizará para crear la tabla o hacer referencia a ella, junto con su prefijo. 
* **locked** : Si se pasa un 1 o true la entidad estará bloqueada para edición en una eventual interfaz gráfica para administración de entidades.
* **create_table** : Se usa para saber si Jarvis Platform debe o no crear la tabla en la DB, en este caso como tenemos la migración no es necesario que se cree una tabla, por eso se entrega como 0
* **table_name** : Si te pasa este parámetro, se usará el nombre arbitrario de la tabla indicado y no se generará automáticamente.

Una vez tenemos la entidad creada podremos agregar campos a la misma ya sea desde el comando que Jarvis Platform da para eso o desde una interfaz gráfica que veremos mas adelante.

## Creando Campos para esta entidad
Una vez mas Jarvis Platform nos da un método en el mismo trait que nos permite agregar campos a esta entidad. Veamos el siguiente ejemplo:

```php
use Hechoenlaravel\JarvisFoundation\Traits\EntityManager;

class FieldsGenerator
{

    use EntityManager;

    /**
     * Create the fields
     * @return mixed
     */
    public function createUsersFields($entity)
    {
        $data = [
            'entity_id' => $entity->id,
            'name' => 'address',
            'description' => 'field Description',
            'slug' => 'address',
            'locked' => 1,
            'create_field' => 1,
            'type' => 'text',
            'options' => [
                'foo' => 'bar'
            ],
            'order' => 1
        ];
        $entity = $this->generateField($data);

        return $entity;
    }
}
```